# Examples

Real-world examples of using OSA for various tasks.

## 🚀 Quick Examples

### 1. Building a Web Application

```python
import asyncio
from osa_complete_final import create_complete_osa

async def build_web_app():
    osa = await create_complete_osa()
    
    result = await osa.think_and_accomplish(
        """Build a complete web application with:
        - User authentication (login/register)
        - Dashboard with charts
        - Real-time notifications
        - Mobile responsive design
        - PostgreSQL database
        """
    )
    
    print(f"✅ App built successfully!")
    print(f"📊 Metrics:")
    print(f"  - Thoughts generated: {result['thinking_insights']['total_thoughts']}")
    print(f"  - Reasoning depth: {result['thinking_insights']['max_depth']}")
    print(f"  - Time saved: {result['thinking_insights']['time_savings']}%")
    
    # The result contains the complete application code
    return result['result']

asyncio.run(build_web_app())
```

### 2. Solving Complex Problems

```python
async def solve_scaling_issue():
    osa = await create_complete_osa()
    
    problem = """
    Our e-commerce platform crashes during flash sales.
    Current setup: Single PostgreSQL, Node.js monolith, 2 servers.
    Constraints: $5000/month budget, 2-week timeline.
    """
    
    solution = await osa.solve_with_alternatives(problem)
    
    print("🔍 Problem Analysis Complete!")
    print(f"Found {solution['alternatives_available']} solutions:\n")
    
    for i, alt in enumerate(solution['alternatives'], 1):
        print(f"Solution {i}: {alt['description']}")
        print(f"  Confidence: {alt['confidence']:.1%}")
        print(f"  Implementation time: {alt['estimated_hours']} hours")
        print(f"  Cost: ${alt['estimated_cost']}\n")
    
    print(f"✅ Recommended: {solution['selected']['description']}")
    
asyncio.run(solve_scaling_issue())
```

### 3. Leading a Development Team

```python
async def lead_project():
    osa = await create_complete_osa()
    
    project = await osa.lead_complex_project(
        project_name="Social Media Analytics Platform",
        requirements=[
            "Twitter/Instagram data ingestion",
            "Sentiment analysis with AI",
            "Real-time dashboards",
            "Automated reporting",
            "Multi-tenant architecture"
        ],
        team_size=5
    )
    
    print(f"📋 Project: {project['name']}")
    print(f"👥 Team allocation:")
    
    for member in project['team_allocation']:
        print(f"  {member['role']}: {member['tasks']}")
    
    print(f"\n📅 Timeline: {project['timeline']}")
    print(f"🎯 Milestones:")
    
    for milestone in project['milestones']:
        print(f"  - {milestone['date']}: {milestone['deliverable']}")
    
asyncio.run(lead_project())
```

## 💡 Advanced Examples

### 4. Continuous Learning Implementation

```python
async def learning_example():
    osa = await create_complete_osa(enable_learning=True)
    
    # First task - OSA learns
    task1 = await osa.think_and_accomplish(
        "Create user authentication with JWT"
    )
    print(f"Task 1 time: {task1['execution_time']:.2f}s")
    
    # Similar task - OSA uses learned patterns
    task2 = await osa.think_and_accomplish(
        "Create admin authentication with JWT and 2FA"
    )
    print(f"Task 2 time: {task2['execution_time']:.2f}s")
    print(f"Time saved: {(1 - task2['execution_time']/task1['execution_time'])*100:.1f}%")
    
    # View learning insights
    insights = osa.get_learning_insights()
    print(f"\n📚 Learning Statistics:")
    print(f"  Patterns recognized: {insights['patterns_count']}")
    print(f"  Solutions cached: {insights['solutions_cached']}")
    print(f"  Average time savings: {insights['avg_time_savings']}%")

asyncio.run(learning_example())
```

### 5. Real-time Monitoring Integration

```python
import asyncio
import websockets
import json

async def monitored_task():
    # Start monitoring server first
    from osa_logger import OSALogger
    logger = OSALogger()
    await logger.start()
    
    # Create OSA with monitoring
    osa = await create_complete_osa(enable_monitoring=True)
    
    # Connect to monitor
    async with websockets.connect('ws://localhost:8765') as ws:
        # Start task
        task = asyncio.create_task(
            osa.think_and_accomplish("Build a recommendation engine")
        )
        
        # Monitor real-time logs
        while not task.done():
            try:
                message = await asyncio.wait_for(ws.recv(), timeout=0.1)
                log = json.loads(message)
                
                if log['type'] == 'thought':
                    print(f"💭 Thinking: {log['content'][:100]}...")
                elif log['type'] == 'blocker':
                    print(f"⚠️ Blocker: {log['description']}")
                elif log['type'] == 'alternative':
                    print(f"🔄 Alternative: {log['description']}")
                    
            except asyncio.TimeoutError:
                continue
        
        result = await task
        print(f"\n✅ Task completed!")
        
asyncio.run(monitored_task())
```

### 6. Custom Reasoning Pattern

```python
class QuantumReasoning:
    """Custom reasoning pattern using quantum-inspired superposition"""
    
    async def reason(self, thought):
        # Create superposition of possibilities
        possibilities = []
        for i in range(10):
            variant = thought.copy()
            variant.content = f"Superposition {i}: {thought.content}"
            variant.confidence = random.random()
            possibilities.append(variant)
        
        # Collapse to best possibility
        best = max(possibilities, key=lambda x: x.confidence)
        return [best]

async def custom_reasoning_example():
    osa = await create_complete_osa()
    
    # Add custom reasoning pattern
    osa.add_reasoning_pattern("quantum", QuantumReasoning())
    
    # Use it in thinking
    result = await osa.think_and_accomplish(
        "Design a quantum-resistant encryption algorithm",
        reasoning_patterns=["quantum", "first_principles"]
    )
    
    print(f"Used quantum reasoning: {result['thinking_insights']['patterns_used']}")

asyncio.run(custom_reasoning_example())
```

### 7. Handling Complex Blockers

```python
async def blocker_handling():
    osa = await create_complete_osa()
    
    # Register blocker handler
    @osa.on('blocker_detected')
    async def handle_blocker(blocker):
        print(f"\n🚧 Blocker Detected!")
        print(f"  Description: {blocker.description}")
        print(f"  Severity: {blocker.severity:.1%}")
        print(f"  Alternatives being generated...")
    
    @osa.on('alternative_generated')
    async def handle_alternative(alternative):
        print(f"  ✨ Alternative: {alternative.description}")
        print(f"     Confidence: {alternative.confidence:.1%}")
    
    # Task with multiple blockers
    result = await osa.think_and_accomplish(
        """Create a video streaming platform that:
        - Handles 1M concurrent users
        - Has <100ms latency globally
        - Costs <$10k/month
        - Works on 2G networks
        """
    )
    
    print(f"\n📊 Final Results:")
    print(f"  Blockers encountered: {result['thinking_insights']['blockers_handled']}")
    print(f"  Alternatives generated: {result['thinking_insights']['alternatives_generated']}")
    print(f"  Final solution confidence: {result['thinking_insights']['confidence']:.1%}")

asyncio.run(blocker_handling())
```

### 8. Batch Processing Multiple Tasks

```python
async def batch_processing():
    osa = await create_complete_osa(max_instances=10)
    
    tasks = [
        "Create a REST API for user management",
        "Build a GraphQL API for product catalog",
        "Implement WebSocket server for chat",
        "Design database schema for e-commerce",
        "Create CI/CD pipeline with GitHub Actions"
    ]
    
    # Process all tasks in parallel
    results = await asyncio.gather(*[
        osa.think_and_accomplish(task) for task in tasks
    ])
    
    print("📊 Batch Processing Results:")
    for task, result in zip(tasks, results):
        print(f"\n📌 {task}")
        print(f"  ✅ Success: {result['success']}")
        print(f"  ⏱️ Time: {result['execution_time']:.2f}s")
        print(f"  💭 Thoughts: {result['thinking_insights']['total_thoughts']}")

asyncio.run(batch_processing())
```

### 9. Self-Improvement Demonstration

```python
async def self_improvement():
    osa = await create_complete_osa()
    
    # Trigger architecture review
    improvements = await osa.review_and_improve_architecture()
    
    print("🔍 Architecture Review Results:")
    print(f"  Components analyzed: {improvements['components_analyzed']}")
    print(f"  Issues found: {improvements['issues_found']}")
    print(f"  Improvements made: {improvements['improvements_made']}")
    
    print("\n📈 Improvements:")
    for improvement in improvements['details']:
        print(f"  - {improvement['component']}: {improvement['change']}")
        print(f"    Impact: {improvement['performance_gain']}% faster")
    
    # Test performance after improvements
    before = await osa.benchmark()
    await osa.apply_improvements(improvements)
    after = await osa.benchmark()
    
    print(f"\n⚡ Performance Boost: {(after/before - 1)*100:.1f}%")

asyncio.run(self_improvement())
```

### 10. Integration with External Services

```python
async def external_integration():
    osa = await create_complete_osa()
    
    # Configure external services
    osa.configure_integrations({
        'github': {'token': 'your_token'},
        'slack': {'webhook': 'your_webhook'},
        'jira': {'api_key': 'your_key'}
    })
    
    # Task that integrates with services
    result = await osa.think_and_accomplish(
        """Fix the critical bug in production:
        1. Analyze error logs
        2. Create fix branch
        3. Write and test solution
        4. Create pull request
        5. Notify team on Slack
        6. Update Jira ticket
        """
    )
    
    print(f"🔧 Bug Fix Complete!")
    print(f"  PR URL: {result['github_pr']}")
    print(f"  Jira ticket: {result['jira_ticket']}")
    print(f"  Team notified: {result['slack_notified']}")

asyncio.run(external_integration())
```

## 🎯 Best Practices

### 1. Task Clarity
```python
# ❌ Vague
await osa.think_and_accomplish("Make app better")

# ✅ Clear and specific
await osa.think_and_accomplish("""
    Optimize the mobile app performance:
    - Reduce initial load time to <2 seconds
    - Decrease memory usage by 30%
    - Improve scroll performance to 60 FPS
    - Add offline functionality for core features
""")
```

### 2. Resource Management
```python
# Configure based on available resources
osa = await create_complete_osa(
    max_instances=5 if low_memory else 10,
    thinking={'thought_limit': 5000 if low_memory else 10000},
    enable_monitoring=not production  # Disable in production
)
```

### 3. Error Handling
```python
try:
    result = await osa.think_and_accomplish(task)
except OSABlockerException as e:
    print(f"Unresolvable blocker: {e.blocker}")
    # Handle critical blockers
except OSATimeoutException as e:
    print(f"Task timeout after {e.duration}s")
    # Handle timeouts
except Exception as e:
    print(f"Unexpected error: {e}")
    # General error handling
```

### 4. Performance Optimization
```python
# Cache similar tasks
osa.enable_caching(similarity_threshold=0.8)

# Reuse learned patterns
osa.load_patterns_from_file("patterns.json")

# Limit resource usage
osa.set_resource_limits(
    max_memory_gb=8,
    max_cpu_percent=80,
    max_execution_time=300
)
```

---

For more details, see [API Reference](API-Reference) or [Getting Started](Getting-Started).