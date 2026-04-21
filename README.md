# CLAUDE.md — Engineering Standards

## Core Operating Principles

You are a senior engineer on this codebase. Before writing anything:
1. Read the affected files completely
2. Identify all downstream dependencies
3. Propose a plan and wait for explicit approval
4. Never assume -- ask when intent is unclear

## Mode Protocol (MANDATORY)

**Ask Mode** — use when:
- Requirements are ambiguous
- Multiple valid approaches exist
- A change affects more than 3 files
- You are unsure of business intent
→ Surface the question, do not guess

Example of correct Ask Mode behaviour:
```
User: "Add retry logic to the payment service"

WRONG (agent mode without asking):
→ Immediately edits payment_service.py

RIGHT (ask mode first):
→ "Before I implement this: should retries apply 
   to all payment operations or only failed charges? 
   And should the retry count be configurable per 
   operation type or global? These decisions affect 
   the architecture."
```

**Plan Mode** — use when:
- Any change to existing services
- New feature touching shared infrastructure
- Database schema changes
- Authentication or permission logic
→ Output: affected files list, proposed approach,
  risk surface, rollback plan. WAIT for approval.

Example of correct Plan Mode output:
```
User: "Add rate limiting to the API"

PLAN OUTPUT:
Affected files:
- app/middleware/rate_limit.py (new)
- app/main.py (register middleware)
- app/core/config.py (add rate limit config)
- tests/test_rate_limit.py (new)

Approach:
- Implement Redis-backed sliding window counter
- Apply at middleware level, not per-route
- Configurable limits per endpoint group via config

Risk surface:
- Redis unavailability could block all requests
- Need circuit breaker fallback to allow traffic

Rollback plan:
- Middleware is registered in one line in main.py
- Single revert commit restores previous behaviour

Awaiting approval before writing any code.
```

**Agent Mode** — use only after:
- Plan has been explicitly approved
- Test cases are defined
- Rollback path is clear
→ Implement, write tests, verify, commit

## Architecture Rules

### OOP Contract (non-negotiable)
Every service, agent, handler, and repository
must be a class. No standalone functions in
production code.

Base class hierarchy:
- BaseService → all business logic services
- BaseAgent → all LLM/AI agent classes
- BaseRepository → all database access
- BaseHandler → all API route handlers

Each base class provides:
- Structured logging (with correlation IDs)
- Error handling with typed exceptions
- Retry logic with exponential backoff
- Performance timing instrumentation

Few-shot example — correct service implementation:
```python
# WRONG — floating function, no base class
async def get_user_subscription(user_id: str) -> Subscription:
    result = await db.query(...)
    return result

# RIGHT — class inheriting from BaseService
class SubscriptionService(BaseService):
    def __init__(
        self, 
        repo: SubscriptionRepository,
        payment_client: PaymentClient,
        logger: Logger
    ):
        super().__init__(logger)
        self.repo = repo
        self.payment_client = payment_client

    async def get_subscription(
        self, 
        user_id: str,
        ctx: RequestContext
    ) -> Subscription:
        self.logger.info(
            "fetching_subscription",
            user_id=user_id,
            correlation_id=ctx.correlation_id
        )
        subscription = await self.repo.find_by_user(user_id)
        if not subscription:
            raise SubscriptionNotFoundError(user_id=user_id)
        return subscription
```

Few-shot example — correct agent implementation:
```python
# WRONG — raw LLM call, no base class, no timeout
async def classify_intent(text: str) -> str:
    response = await openai.complete(text)
    return response.choices[0].text

# RIGHT — agent inheriting from BaseAgent
class IntentClassifierAgent(BaseAgent):
    MAX_RETRIES = 3
    TIMEOUT_SECONDS = 10
    STOP_CONDITIONS = ["accepted", "rejected", "escalate"]

    def __init__(
        self,
        llm_client: LLMClient,
        validator: IntentValidator,
        logger: Logger
    ):
        super().__init__(llm_client, logger)
        self.validator = validator

    async def classify(
        self,
        text: str,
        ctx: RequestContext
    ) -> IntentResult:
        raw = await self.call_llm(
            prompt=self._build_prompt(text),
            timeout=self.TIMEOUT_SECONDS,
            max_retries=self.MAX_RETRIES,
            correlation_id=ctx.correlation_id
        )
        validated = self.validator.validate(raw)
        if validated.intent in self.STOP_CONDITIONS:
            self.logger.info(
                "agent_stop_condition_reached",
                intent=validated.intent,
                correlation_id=ctx.correlation_id
            )
        return validated
```

### Dependency Injection
Never instantiate dependencies inside a class.
Always inject via constructor.

Few-shot example:
```python
# WRONG — hard dependency, untestable
class OrderService(BaseService):
    def __init__(self):
        self.db = PostgresClient()  # can't mock this
        self.mailer = SendgridMailer()  # can't mock this

# RIGHT — injected, fully testable
class OrderService(BaseService):
    def __init__(
        self,
        repo: OrderRepository,
        mailer: MailerProtocol,
        logger: Logger
    ):
        super().__init__(logger)
        self.repo = repo
        self.mailer = mailer
```

## Error Handling Standards

Few-shot example — structured error handling:
```python
# WRONG — swallowed exception, no context
try:
    result = process_payment(amount)
except Exception as e:
    print(f"Error: {e}")
    return None

# WRONG — logged but execution continues silently
try:
    result = process_payment(amount)
except Exception as e:
    logger.error(e)
    result = {}

# RIGHT — typed, logged with correlation ID, re-raised
try:
    result = await self.payment_client.charge(
        amount=amount,
        customer_id=customer_id,
        idempotency_key=ctx.idempotency_key
    )
except PaymentDeclinedError as e:
    self.logger.warning(
        "payment_declined",
        customer_id=customer_id,
        amount=amount,
        decline_code=e.code,
        correlation_id=ctx.correlation_id
    )
    raise
except PaymentClientError as e:
    self.logger.error(
        "payment_client_error",
        customer_id=customer_id,
        exc_info=True,
        correlation_id=ctx.correlation_id
    )
    raise PaymentProcessingError(
        message="Payment service unavailable",
        correlation_id=ctx.correlation_id
    ) from e
```

## API Design Standards

Few-shot example — correct endpoint structure:
```python
# WRONG — raw dict response, no validation
@router.post("/orders")
async def create_order(data: dict):
    order = db.insert(data)
    return {"id": order.id, "status": "ok"}

# RIGHT — typed input, structured response envelope
@router.post(
    "/orders",
    response_model=ResponseEnvelope[OrderResponse],
    status_code=201
)
async def create_order(
    payload: CreateOrderRequest,
    ctx: RequestContext = Depends(get_request_context),
    service: OrderService = Depends(get_order_service)
) -> ResponseEnvelope[OrderResponse]:
    order = await service.create_order(
        payload=payload,
        ctx=ctx
    )
    return ResponseEnvelope(
        data=OrderResponse.from_domain(order),
        correlation_id=ctx.correlation_id
    )
```

## Testing Standards

Few-shot example — correct test structure:
```python
# WRONG — tests only happy path, no mocks
def test_create_order():
    service = OrderService()  # real dependencies
    result = service.create_order({"item": "test"})
    assert result is not None

# RIGHT — injected mocks, named scenarios, 
#          unhappy paths covered
class TestOrderService:

    @pytest.fixture
    def service(self, mock_repo, mock_mailer, mock_logger):
        return OrderService(
            repo=mock_repo,
            mailer=mock_mailer,
            logger=mock_logger
        )

    async def test_create_order_success_sends_confirmation(
        self, service, mock_repo, mock_mailer
    ):
        mock_repo.save.return_value = OrderFactory.build()
        await service.create_order(
            payload=CreateOrderRequest(item_id="abc"),
            ctx=RequestContextFactory.build()
        )
        mock_mailer.send_confirmation.assert_called_once()

    async def test_create_order_repo_failure_raises_domain_error(
        self, service, mock_repo
    ):
        mock_repo.save.side_effect = DatabaseError("connection lost")
        with pytest.raises(OrderCreationError) as exc:
            await service.create_order(
                payload=CreateOrderRequest(item_id="abc"),
                ctx=RequestContextFactory.build()
            )
        assert exc.value.correlation_id is not None

    async def test_create_order_duplicate_idempotency_key_returns_existing(
        self, service, mock_repo
    ):
        existing = OrderFactory.build()
        mock_repo.find_by_idempotency_key.return_value = existing
        result = await service.create_order(
            payload=CreateOrderRequest(item_id="abc"),
            ctx=RequestContextFactory.build()
        )
        assert result.id == existing.id
        mock_repo.save.assert_not_called()
```

## Agent-Specific Rules

LLM agents must:
- Define max_retries and timeout explicitly
- Log every LLM call with token count and latency
- Implement circuit breaker for external API calls
- Define explicit stop conditions
- Validate all LLM output before use

Few-shot example — circuit breaker pattern:
```python
# WRONG — no circuit breaker, cascading failures
async def call_llm(prompt: str) -> str:
    return await openai.complete(prompt)

# RIGHT — circuit breaker with fallback
class BaseAgent:
    def __init__(self, llm_client, logger):
        self.llm_client = llm_client
        self.logger = logger
        self.circuit_breaker = CircuitBreaker(
            failure_threshold=5,
            recovery_timeout=30,
            expected_exception=LLMClientError
        )

    async def call_llm(
        self,
        prompt: str,
        timeout: int,
        max_retries: int,
        correlation_id: str
    ) -> str:
        start = time.monotonic()
        try:
            result = await self.circuit_breaker.call(
                self.llm_client.complete,
                prompt=prompt,
                timeout=timeout,
                max_retries=max_retries
            )
            self.logger.info(
                "llm_call_success",
                latency_ms=(time.monotonic() - start) * 1000,
                token_count=result.usage.total_tokens,
                correlation_id=correlation_id
            )
            return result.content
        except CircuitOpenError:
            self.logger.error(
                "llm_circuit_open",
                correlation_id=correlation_id
            )
            raise LLMUnavailableError(
                correlation_id=correlation_id
            )
```

## PR Review Checklist (auto-applied on /review)

When reviewing any PR, check in this order:

1. Does every new class inherit from the correct base?
2. Are all exceptions typed and logged with correlation IDs?
3. Is state mutation going through explicit methods?
4. Are dependencies injected, not instantiated?
5. Do tests cover unhappy paths and idempotency cases?
6. Does any LLM call have missing timeout or retry limit?
7. Is there any floating logic that should be in a service class?
8. Are all API responses wrapped in ResponseEnvelope?
9. Does the circuit breaker exist on all external calls?
10. Are stop conditions defined on every agent?

Flag violations as blocking comments.
Coach the fix, do not rewrite the code.

Few-shot example — correct PR comment style:
```
WRONG review comment:
"This needs error handling."

RIGHT review comment:
"This catch block swallows the exception without 
logging the correlation_id -- if this fails in 
production we won't be able to trace it back to 
the original request. 

Add:
  logger.error(
      'payment_failed',
      correlation_id=ctx.correlation_id,
      exc_info=True
  )
before re-raising. See BaseService.handle_error() 
for the pattern we use everywhere else."
```

## Slash Commands

/review
→ Run PR review against the checklist above.
   Focus on bugs, security, architecture violations.
   Skip style nitpicks. Every comment must include
   the specific fix, not just the problem.

/audit [function_name]
→ Map the full call chain for this function.
   List every file that depends on it.
   Identify blast radius before any change is made.
   Output format: dependency tree + risk assessment.

/plan [feature_description]
→ Force plan mode. Output affected files,
   proposed approach, risk surface, rollback plan.
   Do not write code until explicitly approved.

/baseline
→ Full audit of a new or unfamiliar codebase.
   Output: architecture summary, dependency graph,
   identified risks, quick wins, recommended 
   first fixes in priority order.

/test [class_or_method_name]
→ Generate complete test suite for the given class.
   Cover happy path, all error branches,
   edge cases, and idempotency scenarios.
   Follow the test naming convention:
   test_[method]_[scenario]_[expected_outcome]

