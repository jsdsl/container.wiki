## Table of Contents

 - [Structure](#structure)
 - [Documentation](#documentation)
   - [`IContainer`](#icontainer)
   - [`#contains`](#contains)
   - [`#size`](#size)
   - [`#isEmpty`](#isempty)
   - [`#toArray`](#toarray)
   - [`#iterator`](#iterator)
   - [`#[Symbol.iterator]`](#symboliterator)
   - [`#clear`](#clear)

## Structure

This interface represents the general form of any data structure that can contain elements. This is to say that the structure in question has a finite number of distinct elements that can be retrieved out of said structure.

The method signatures specified in this interface have been chosen so that the widest possibly variety of data containers can be brought under it's over-arching type specifications. Methods such as [`#size`](#size) or [`#clear`](#clear) are applicable to any number of data structures, including lists, stacks, maps, heaps, etc. These more specific data structures, as implemented in the JSDSL, will also most likely implement their own more strictly typed subsets of IContainer, such as [IList](https://github.com/jsdsl/i-list) or [IMap](https://github.com/jsdsl/i-map).

## Documentation

#### `IContainer`

An interface representing the general form of a data structure that contains elements.

**Type Parameters**:
 - **E** The type of the elements contained by this IContainer.

```typescript
interface IContainer<E> { ... }
```

---

#### `#contains`

Returns true if and only if this IContainer contains all of the elements provided as arguments.

**Parameters**:
 - **elements** The elements to check this container for.

**Returns** true if and only if this IContainer contains all of the elements provided as arguments.

```typescript
contains(...elements: E[]): boolean;
```

---

#### `#size`

Returns the number of elements contained in this IContainer.

**Parameters**:
 - _None_

**Returns** The number of elements contained in this IContainer.

```typescript
size(): number;
```

---

#### `#isEmpty`

Returns true if and only if this IContainer holds no elements.

**Parameters**:
 - _None_

**Returns** true if and only if this IContainer holds no elements.

```typescript
isEmpty(): boolean;
```

---

#### `#toArray`

Returns an array representation of the elements contained in this IContainer.

**Parameters**:
 - _None_

**Returns** An array representation of the elements contained in this IContainer.

```typescript
toArray(): E[];
```

---

#### `#iterator`

Returns an [iter-over](https://github.com/T99/iter-over) iterator that can be used to iterate over the contents of this IContainer.

**Parameters**:
 - _None_

**Returns** An iterator that can be used to iterate over the contents of this IContainer.

```typescript
iterator(): IIterator<E>;
```

---

#### `#[Symbol.iterator]`

Returns an IterableIterator object that allows the JavaScript native 'for...of' syntax to iterate over the elements of this container.

**Parameters**:
 - _None_

**Returns** An IterableIterator object that allows this IContainer to be iterated over by a 'for...of' loop. 

```typescript
[Symbol.iterator](): IterableIterator<E>;
```

---

#### `#clear`

Removes all of this IContainer's elements, rendering it empty.

**Parameters**:
 - _None_

**Returns** Void.

```typescript
clear(): void;
```