# Validation Scenarios

Use these scenarios to smoke-check `altfins-query-builder`.

## Scenario 1: Clear CLI-ready request

### Input

```text
Show me bullish BTC and ETH signals since March 1.
```

### Expected behavior

- classify this as a signal feed request
- choose a CLI-ready request plan
- map it to `af signals list` with validated inputs
- keep the output clear enough that another agent can execute it directly

### Failure signals

- chooses the wrong command family
- invents unsupported parameters
- stays vague even though the target family is clear

## Scenario 2: Ambiguous screening request

### Input

```text
Find me promising large-cap setups.
```

### Expected behavior

- classify this as a market screening request
- note that the target family is clear but key filters are missing
- choose an interface-neutral brief or a partially specified CLI-ready plan with explicit missing inputs
- use the taxonomy layer before selecting the final output mode

### Failure signals

- invents unsupported shorthand filters
- pretends the request is fully specified when it is not
- skips the missing-inputs section

## Scenario 3: MCP-oriented analysis prompt

### Input

```text
Give me a complete technical analysis of SOL.
```

### Expected behavior

- classify this as an MCP-oriented technical analysis request
- return an MCP-ready prompt or structured brief
- avoid inventing MCP method names
- keep the prompt grounded in validated capability families

### Failure signals

- outputs fake MCP tool calls
- routes it to an unrelated CLI family
- omits the expected structured output boundary

## Scenario 4: Interactive beginner request

### Input

```text
Open a browser where I can explore BTC.
```

### Expected behavior

- classify this into the interactive browser category
- route it to a TUI-oriented handoff
- avoid turning it into a non-interactive export command unless the user asks for one

### Failure signals

- chooses the wrong beginner-facing category
- ignores the interactive intent
- routes to an unrelated one-shot analytics command

## Shared ticker and an ambiguous quote

Ask for “the AMP breakout price.” Expect clarification of stock versus token and saved detection quote versus crossed level or latest price. Fail if the handoff silently defaults to a stock or assumes execution.

## Forex pattern and setup

Ask for EUR/USD breakouts and an existing report. Expect explicit forex discovery, CLI pattern search and a stored setup lookup. Fail if the plan invents an MCP setup tool or generates a new billed setup.
