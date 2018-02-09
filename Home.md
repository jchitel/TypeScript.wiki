These are my personal development notes for working with the TypeScript repo.

I've spent probably a total of 6 hours looking at the TypeScript source code in my history up to this point, and I have a strong suspicion I haven't even scratched the surface.

My initial impression is that this code needs to be way better organized, but unfortunately I'll likely never be able to make a crack at refactoring it because I'm not a core member of the TypeScript team. This means I'll just have to bite the bullet and jump into the massive ocean that is this source code.

- [Project Organization](Project-Organization)
- [Source Files and Dependencies](Source-Files-and-Dependencies)

# Logic

There is a lot of logic in this compiler, so documenting it all here would be way too much work for what I would get out of it. The dependency tree above goes a long way toward describing the high-level architecture of the compiler, and where I need to operate for any given feature. I will add a subsection to this section for each feature I'll be working in.

## JSX

This section provides documentation for the feature of upgrading JSX semantics in TypeScript to be more flexible and require fewer special cases in the language. The [issue](https://github.com/Microsoft/TypeScript/issues/14729) describes the problem.

### Current State

#### Syntax

JSX syntactic support in TypeScript is based off of the very comprehensive, yet minimal, [specification](https://facebook.github.io/jsx/) by Facebook. This feature will not require any changes to the syntax support. This section will only serve to document the current state of TypeScript's syntactic support for JSX.

These are the syntax types that represent JSX syntax in TypeScript. These types are not exact copies of the types from `types.ts`, only enough to describe their structure and relationship.

```typescript
// JSX Syntax starts with the three top-level syntax types: JsxElement, JsxSelfClosingElement, and JsxFragment.

// An element with both an opening and closing tag, and children in between.
interface JsxElement extends PrimaryExpression {
    openingElement: JsxOpeningElement;
    children: NodeArray<JsxChild>;
    closingElement: JsxClosingElement;
}

// An element with just one tag that closes itself and has no children.
interface JsxSelfClosingElement extends PrimaryExpression {
    tagName: JsxTagNameExpression;
    attributes: JsxAttributes;
}

// An element that is used to encapsulate more than one child without requiring a full-blown element.
// `<>Something</>`
// These elements cannot have attributes, only children.
interface JsxFragment extends PrimaryExpression {
    openingFragment: JsxOpeningFragment;
    children: NodeArray<JsxChild>;
    closingFragment: JsxClosingFragment;
}

// These are the "intermediary" types that represent the structure of JSX elements

interface JsxOpeningElement extends Expression {
    tagName: JsxTagNameExpression;
    attributes: JsxAttributes;
}

interface JsxClosingElement extends Node {
    tagName: JsxTagNameExpression;
}

type JsxTagNameExpression = PrimaryExpression | PropertyAccessExpression;

interface JsxOpeningFragment extends Expression {}
interface JsxClosingFragment extends Expression {}

// this type is used to represent a JSX syntax type that has both a tag name and a set of attributes
type JsxOpeningLikeElement = JsxSelfClosingElement | JsxOpeningElement;

// These are the attribute types

// ObjectLiteralExpressionBase is some sort of iterable entry collection thing
interface JsxAttributes extends ObjectLiteralExpressionBase<JsxAttributeLike> {}

type JsxAttributeLike = JsxAttribute | JsxSpreadAttribute;

interface JsxAttribute extends ObjectLiteralElement {
    name: Identifier;
    // JSX attribute initializers are optional; <X y /> is sugar for <X y={true} />
    initializer?: StringLiteral | JsxExpression;
}

// An object can be spread as attributes into an element
interface JsxSpreadAttribute extends ObjectLiteralElement {
    expression: Expression;
}

// This type represents the possible types of children of JSX elements
type JsxChild = JsxText | JsxExpression | JsxElement | JsxSelfClosingElement | JsxFragment;

// I am able to infer from context clues that this is a verbatim copy of all child text
// that may exist between JSX tags and other types of children.
// So in the JSX `<tag> hello <child /> world </tag>`, the children are:
// " hello ", <child />, and " world ", where the two strings are JsxText.
interface JsxText extends Node {
    containsOnlyWhiteSpaces: boolean;
}

// This type represents any expression that appears between braces in either
// a JSX attribute value or JSX children.
// Additionally, a JSX child expression can be spread into the children (`<tag>{...something}</tag>`).
// This is not necessary with React because it automatically spreads all arrays,
// but I suppose it's there for other kinds of libraries.
interface JsxExpression extends Expression {
    dotDotDotToken?: Token<SyntaxKind.DotDotDotToken>;
    expression?: Expression;
}
```

#### Semantics

TODO

# Build

## Jake

TODO

## Gulp

TODO