## Templates
Preferences > Java > Editor > Templates

### logger
- Context: Java
- Description: insert a logger named after the current class
- Automatically insert
```java
${:import(org.slf4j.Logger,org.slf4j.LoggerFactory)}
private static final Logger log = LoggerFactory.getLogger(${enclosing_type}.class);
```