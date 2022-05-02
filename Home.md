# Installation
```
yarn add redab
```
# Motivation

### Reusability
A common issue arises when you need to create multiple instances of a component which previously relied on a singleton to hold its values. With redab, all state variables can actually store multiple versions of the data, allowing effortless reusability. The code looks the same for reusable components and singleton components.
### Performance
Redab maintains a dependency graph and every node in the graph knows its subscribers. So when value updates, only the functions and components that are connected to that node will every recalculate.
### Data Streams
Since every node knows its subscribers, a streaming node can automatically close a socket when there are no subscribers and resubscribes when a relevant component mounts. This allows for complex dependency graphs while retaining optimal performance and maintainability.
### Async Data
Async selectors are a core part of redab. They allow you subscribe to data in a database or performance async calculations in a web worker. Just like with normal selectors, they are only called when there is at least one subscribed component and their inputs change.
### Bundle Size
At less than 10kb gzipped, it is far less than other popular state management libraries. Additionally, redab's architecture is very conducive to code splitting.
### Dev Tools
There is a single store which allows you to subscribe to all updates to state and other events that occur. Because the architecture, it allows for visualization the dependency graph.