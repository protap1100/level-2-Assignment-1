Question: How do Pick and Omit utility types prevent code duplication while creating specialized "slices" of a master interface? Discuss how this keeps your code DRY (Don't Repeat Yourself).

Answer: In TypeScript, Pick and Omit utility types help developers create smaller and specialized versions of a large interface without rewriting the same properties repeatedly.

Pick is used when we need only specific properties from a main interface.
On the other hand, Omit is used when we want everything except a few properties.

These utility types help prevent code duplication because the original interface acts as a single source of truth. Instead of manually creating multiple similar interfaces, developers can generate smaller “slices” directly from the main interface.

This keeps code DRY (Don’t Repeat Yourself) by:

reducing repeated property definitions,
making code easier to maintain,
automatically updating related types when the main interface changes,
and reducing the chance of errors or inconsistencies.

Overall, Pick and Omit make TypeScript code cleaner, more reusable, and easier to manage, especially in large applications.