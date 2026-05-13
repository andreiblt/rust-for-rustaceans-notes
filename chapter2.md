# Chapter 2 Types

## Monomorphization

### Static Dispatch `impl T`
Since the compiler has a lot of copies of a generic function and jump from address to address to use the correct one, separating the non-generic code from the generic one means less work for the compiler => increase of address jumping.

### Dynamic Dispatch `&dyn T`
Based on the `VTable` of the type, the specific address of the required method is retrieved. Wide pointers are used here because `T` is not `Sized`. 

> !Page 28: dif between both!

`Foo { type Bar; }`, `Bar` -> associated type (if there should be only one implementation)
`Foo<T>`, `T` -> generic type paramenter (otherwise)

### Orpan rule and Coherence
You can implement a trait or a type only if the trait or the type are *local* to the crate.

#### Blanket Implementation
`impl<T> MyTrait for T where T: etc`, only the crate that declares `MyTrait` may have a blanket implementation.

#### Fundamental Types
Types such as `&`, `&mut` and `Box`, are exempted from the Orphan Rule. 

#### Covered Implementation
In cases where a foreign trait has to implemented for a foreign type the only way is to use at least one local type.
`impl From<MyType> for Vec<i32>`

> `impl<T> ForeignTrait<LocalType, T>` != `impl<T> ForeignTrait<T, LocalType>`, the later will fail.
> The convention is to use the local type in the first place in order to remove any possibility of conflicting impls.
