# API Reference

## 🎯 Core Classes

### OSACompleteFinal

The main entry point for OSA functionality.

```python
from osa_complete_final import create_complete_osa

osa = await create_complete_osa(
    max_claude_instances=10,
    enable_learning=True,
    enable_monitoring=True
)
```

#### Methods

##### `think_and_accomplish(goal: str) -> Dict[str, Any]`

Execute a task with full thinking capabilities.

```python
result = await osa.think_and_accomplish(
    "Build a viral social media app"
)
```

**Parameters:**
- `goal` (str): The task or goal to accomplish

**Returns:**
- `Dict` containing:
  - `success` (bool): Whether task completed successfully
  - `result`: The actual output/deliverable
  - `summary` (str): Human-readable summary
  - `thinking_insights`: Detailed thinking metrics
  - `execution_time` (float): Time taken in seconds

##### `lead_complex_project(project_name: str, requirements: List[str], team_size: int) -> Dict`

Lead a complex multi-part project.

```python
project = await osa.lead_complex_project(
    project_name="E-Commerce Platform",
    requirements=["Auth", "Catalog", "Cart", "Payment"],
    team_size=5
)
```

##### `solve_with_alternatives(problem: str) -> Dict`

Solve a problem with multiple alternative paths.

```python
solution = await osa.solve_with_alternatives(
    "Database performance issues"
)
```

##### `think_continuously_about(topic: str, duration_seconds: int) -> Dict`

Think deeply about a topic for a specified duration.

```python
insights = await osa.think_continuously_about(
    topic="User engagement strategies",
    duration_seconds=60
)
```

### ContinuousThinkingEngine

The cognitive engine powering OSA's thinking.

```python
from osa_continuous_thinking import ContinuousThinkingEngine

engine = ContinuousThinkingEngine()
```

#### Methods

##### `generate_thoughts(topic: str, count: int) -> List[Thought]`

Generate multiple thoughts about a topic.

```python
thoughts = await engine.generate_thoughts(
    topic="viral mechanics",
    count=1000
)
```

##### `create_reasoning_chain(thought: Thought, depth: int) -> ReasoningChain`

Create a nested reasoning chain.

```python
chain = await engine.create_reasoning_chain(
    thought=initial_thought,
    depth=5
)
```

##### `find_connections(thoughts: List[Thought]) -> Graph`

Discover connections between thoughts.

```python
connections = engine.find_connections(thoughts)
```

### ContinuousLearningSystem

Manages learning and pattern recognition.

```python
from osa_continuous_learning import ContinuousLearningSystem

learner = ContinuousLearningSystem()
```

#### Methods

##### `learn_from_task(task: str, result: Any, metrics: Dict)`

Learn from completed task.

```python
await learner.learn_from_task(
    task="Build chat app",
    result=app_code,
    metrics={'time': 120, 'quality': 0.95}
)
```

##### `find_similar_patterns(task: str) -> List[Pattern]`

Find patterns similar to current task.

```python
patterns = await learner.find_similar_patterns(
    "Create user authentication"
)
```

## 📊 Data Types

### Thought

Represents a single thought in OSA's mind.

```python
@dataclass
class Thought:
    id: str
    content: str
    context: str
    depth: int
    confidence: float
    connections: List[str]
    timestamp: datetime
    reasoning_pattern: str
```

### ReasoningChain

Represents nested reasoning.

```python
@dataclass
class ReasoningChain:
    root_thought: Thought
    chain: List[List[Thought]]  # Nested levels
    depth: int
    confidence: float
    conclusion: str
```

### Context

Represents a thinking context.

```python
@dataclass
class Context:
    name: str
    thoughts: List[Thought]
    priority: int
    constraints: List[str]
    resources: Dict[str, Any]
```

### Blocker

Represents an obstacle.

```python
@dataclass
class Blocker:
    id: str
    description: str
    severity: float  # 0.0 to 1.0
    alternatives: List[Alternative]
    detected_at: datetime
```

### Alternative

Represents an alternative solution.

```python
@dataclass
class Alternative:
    id: str
    description: str
    confidence: float
    estimated_time: float
    resources_required: List[str]
```

## ⚙️ Configuration

### Environment Variables

```bash
# Core Settings
OSA_MAX_INSTANCES=10           # Max parallel Claude instances
OSA_THINKING_DEPTH=10          # Max reasoning chain depth
OSA_THOUGHT_LIMIT=10000        # Max simultaneous thoughts

# Learning Settings
OSA_LEARNING_ENABLED=true      # Enable learning system
OSA_PATTERN_CACHE_SIZE=1000    # Pattern cache size
OSA_SOLUTION_CACHE_SIZE=500    # Solution cache size

# Performance Settings
OSA_PARALLEL_THOUGHTS=100      # Parallel thought processing
OSA_CACHE_TTL=3600            # Cache TTL in seconds
OSA_MEMORY_LIMIT_GB=8         # Memory limit in GB

# Monitoring
OSA_MONITORING_PORT=8765       # WebSocket monitoring port
OSA_LOG_LEVEL=INFO            # Logging level
OSA_METRICS_ENABLED=true      # Enable metrics collection
```

### Configuration Object

```python
config = {
    'max_instances': 10,
    'thinking': {
        'max_depth': 10,
        'thought_limit': 10000,
        'parallel_processing': True
    },
    'learning': {
        'enabled': True,
        'pattern_threshold': 0.8,
        'cache_similar_solutions': True
    },
    'monitoring': {
        'websocket_port': 8765,
        'enable_web_ui': True,
        'log_thoughts': True
    }
}

osa = await create_complete_osa(**config)
```

## 🔄 Events

### Event Handlers

Register handlers for OSA events:

```python
@osa.on('thought_generated')
async def handle_thought(thought: Thought):
    print(f"New thought: {thought.content}")

@osa.on('blocker_detected')
async def handle_blocker(blocker: Blocker):
    print(f"Blocker: {blocker.description}")

@osa.on('task_completed')
async def handle_completion(result: Dict):
    print(f"Task done: {result['summary']}")
```

### Available Events

- `thought_generated`: New thought created
- `reasoning_chain_complete`: Reasoning chain finished
- `blocker_detected`: Obstacle encountered
- `alternative_generated`: Alternative solution created
- `pattern_recognized`: Pattern match found
- `solution_cached`: Solution saved to cache
- `task_started`: Task execution began
- `task_completed`: Task finished successfully
- `task_failed`: Task failed with error
- `learning_update`: Learning system updated

## 🧩 Extensions

### Custom Reasoning Pattern

```python
class CustomReasoning:
    async def reason(self, thought: Thought) -> List[Thought]:
        # Custom reasoning logic
        return new_thoughts

osa.add_reasoning_pattern("custom", CustomReasoning())
```

### Custom Problem Solver

```python
class CustomSolver:
    async def solve(self, problem: str) -> Alternative:
        # Custom solving logic
        return Alternative(...)

osa.register_solver("custom", CustomSolver())
```

## 📝 Examples

### Basic Task Execution

```python
import asyncio
from osa_complete_final import create_complete_osa

async def main():
    osa = await create_complete_osa()
    
    result = await osa.think_and_accomplish(
        "Create a REST API for user management"
    )
    
    print(f"Success: {result['success']}")
    print(f"Summary: {result['summary']}")
    print(f"Thoughts: {result['thinking_insights']['total_thoughts']}")

asyncio.run(main())
```

### With Event Handling

```python
async def main():
    osa = await create_complete_osa()
    
    thoughts_count = 0
    
    @osa.on('thought_generated')
    async def count_thoughts(thought):
        nonlocal thoughts_count
        thoughts_count += 1
    
    await osa.think_and_accomplish("Build a chat app")
    print(f"Generated {thoughts_count} thoughts")
```

### Custom Configuration

```python
async def main():
    osa = await create_complete_osa(
        max_instances=5,
        thinking={'max_depth': 15},
        learning={'enabled': True, 'pattern_threshold': 0.9}
    )
    
    result = await osa.think_and_accomplish("Complex task")
```

---

For more examples, see [Examples](Examples). For architecture details, see [Architecture](Architecture).