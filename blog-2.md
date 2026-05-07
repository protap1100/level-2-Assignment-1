Question: How do Pick and Omit utility types prevent code duplication while creating specialized "slices" of a master interface? Discuss how this keeps your code DRY (Don't Repeat Yourself).

Answer: Pick and Omit utility types in TypeScript help developers create smaller versions of a large interface without rewriting the same properties again and again.

Pick is used when you want only a few specific properties from a main interface.
Omit is used when you want everything except certain properties.

This prevents code duplication because the original interface works as a single source of truth. Instead of creating many similar interfaces manually, developers can generate specialized “slices” from the main one.

This keeps code DRY (Don’t Repeat Yourself) by:

reducing repeated property definitions,
making code easier to maintain,
automatically updating related types when the main interface changes,
and lowering the chance of mistakes or inconsistencies.

Overall, Pick and Omit make TypeScript code cleaner, more reusable, and easier to manage in large applications.