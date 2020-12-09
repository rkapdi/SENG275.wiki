### Mock based tests become quickly become over complicated with projects with weak system design.

### Devs should only mock objects they can change.

### Mock based tests hinder refactoring
 - Mock tests depend on many other objects, refactoring can cause problems for the mock tests.
 - Mocking tests causes couplings with the implementation code, any change in that can break down tests.

### Can be slow and complex.
 - Mocking every class interaction can cause a lot of growth of polymorphic interfaces which will slow down the testing.
 - Mocking interacting classes can get complex since all data pathways have to be mocked.