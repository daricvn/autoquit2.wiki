# Git Branching
- Main Branch: master
- To work on: dev
- Sprint branch: canary

Whenever you implement a new branch, follow this naming rule: `<ticket number>-<branch description>`

Always leave a meaningful commit message, a summary of things you did in the commit

## Coding Principles
- Do follow SOLID principles
- Do add compiler rules on working on multi-platform code
- Do wrapping code consistently when using if-else clauses. I.E. 

```
if (condition) doSomething() else doNothing();
```

or 

```
if (condition)
{
   doSomething();
}
else
{
   doNothing();
}
```
- Do NOT use `public static fields`, use `public static Property` instead.

## Naming Rule
- Constant Variable: `ALL_CAPS`
- Private Fields: `_privateFields`
- Private Static Fields: `m_privateStaticFields`
- Public Fields: `camelCase`
- Classes/Methods/Functions/Properties: `PascalCase`
- Interface name: `INameOfInterface`
