---
layout: post
title: Public by Default Is Backwards
description: A public member of an internal type is a promise the type cannot keep.
image: /img/public-by-default.jpg
published: true
tags:
- .NET
---

<!-- Hero photo: "Green Wooden Door with Brass Handle" by Butwhosamy on Pexels, free license: https://www.pexels.com/photo/green-wooden-door-with-brass-handle-34177709/ -->

A public member of an internal type is a promise the type cannot keep. It looks public, it reads public, but nothing outside the assembly can use it. Worse, if the type ever becomes public, every one of those members joins the public API without anyone deciding.

This is the same argument I make about [sealing classes](/2026/12/09/inheritance-by-default-is-backwards/). Inheritance should be a choice, not a default. Accessibility should be a choice too. Here the default isn't the compiler's—C# defaults class members to `private`—it's ours: reaching for `public` the moment a member needs to be seen outside its class.

<!--excerpt-->

## The promotion problem

In C#, this compiles:

```csharp
internal class Invoice
{
    public decimal Total { get; }
    public void Send() { }
}
```

At compile time, `public` and `internal` have the same effective reach here. `Total` and `Send` are only as visible as `Invoice`, and `Invoice` is internal.

Suppose a new feature needs `Invoice` and its `Total` to be part of the public API. You change one word:

```csharp
public class Invoice
{
    public decimal Total { get; }
    public void Send() { }
}
```

Now `Send` is public too. Not because anyone decided it should be, but because it was already labelled public. The compiler is happy. Your users can now call it, depend on it, and complain when you change it. If `Invoice` had ten public members, all ten joined the public API in the same keystroke.

A class you never designed for inheritance should not invite subclasses. In the same way, a member you never designed for public use should not become public just because its type did.

## What `public` means

One reply is that `public` is not redundant. In C#, `public` doesn't mean "visible outside the assembly". It means "visible to anyone who can see the containing type". On that reading, `public` on a member of an internal type isn't redundant, but neither is `internal`.

Both state where the member belongs if the type's accessibility changes: `public` puts it in the widest surface the type allows, and `internal` keeps it in the assembly. My argument is that `internal` should be the direction chosen by default, because widening a type should not silently widen every member with it.

[Eric Lippert favoured public over internal in 2014](https://ericlippert.com/2014/09/15/internal-or-public/). His test is: if you made the type public, would you have to change the member from internal to public? If yes, it should have been public all along. He also points out that interface implementations force the issue. An internal class implementing an internal interface still needs its implicit implementations to be public.

[Stepan Stulov, commenting on Eric's post](https://ericlippert.com/2014/09/15/internal-or-public/#comment-123375), used this image to separate declared accessibility from effective accessibility:

> An open door in a closed building is still an open door, even though you can't enter it from the street.

The image is right, but it needs a second level. The building is the type. Its outer gate is the type's accessibility. Its inner doors are the public members. While the outer gate is shut, no one from the street can reach an open inner door. The day the outer gate opens, every open inner door becomes a way in, and someone has to remember to close the ones that shouldn't be. One inner door is easy to remember. Ten is not. Opening the outer gate is a deliberate act. Leaving the inner doors open is not. Close them before the gate opens, so that every way in is a door someone chose to open.

A member cannot be more visible than its type. Labelling it `public` on an internal type makes a promise that takes effect only when the type becomes public—by accident, not by decision. I'd rather keep the member internal and make each promotion a decision.

## Prior art

Several tools already come close. [NDepend](https://www.ndepend.com/default-rules/nd1807-avoid-public-methods-not-publicly-visible) warns about public methods whose parent type is not public. [ReSharper](https://www.jetbrains.com/help/resharper/MemberCanBeInternal.html) goes further in a different direction: its inspection suggests internal for a public type or member that is not used outside the current assembly. Both are external tools, not part of the build—they only help people who have them installed and running.

To enforce the rule for everyone on every build, it has to be a Roslyn analyser package. On NuGet there are at least three packages with the rule:

- [Gu.Analyzers](https://www.nuget.org/packages/Gu.Analyzers) has [GU0073](https://github.com/GuOrg/Gu.Analyzers/blob/master/documentation/GU0073.md), "Member of non-public type should be internal".
- [StyleCop.Analyzers](https://www.nuget.org/packages/StyleCop.Analyzers) has [SA1415](https://github.com/DotNetAnalyzers/StyleCopAnalyzers/blob/master/documentation/SA1415.md), "Do not use public on members of internal types".
- [SonarAnalyzer.CSharp](https://www.nuget.org/packages/SonarAnalyzer.CSharp) has [S3059](https://rules.sonarsource.com/csharp/RSPEC-3059), "Types should not have members with visibility set higher than the type's visibility".

Each one is a bundle of opinions about many things, and installing it brings all of its rules with it. You can disable the rest, but then you are maintaining a blocklist against rules that future versions may add. I want a package that does one thing.

## Breaking the habit

C# is not going to change how `public` interacts with the containing type, but we can make the redundant case explicit with [Enamel](https://www.nuget.org/packages/Enamel), a [.NET source code analysis](https://learn.microsoft.com/dotnet/fundamentals/code-analysis/overview) package that warns with [ENAM0001](https://github.com/adamralph/code-analysis/blob/main/docs/rules/ENAM0001.md) on any explicit public member or nested type of a type that is not visible outside the assembly:

> Member 'Send' of type 'Invoice' should be internal

Enamel's "Make internal" code fix replaces `public` with `internal`:

```csharp
internal class Invoice
{
    internal void Send() { }
}
```

For a property, indexer, or event, it also adjusts accessor modifiers: `protected` becomes `private protected`, and `protected internal` or `internal` is removed.

Where the language requires `public`—such as implicit interface implementations, overrides of public base members, operators, foreach pattern members, attribute arguments, parameterless struct constructors, and non-sealed record copy constructors—Enamel stays quiet. It also exempts ASP.NET Core controller actions, because MVC only discovers public actions. The [complete list of exclusions](https://github.com/adamralph/code-analysis/blob/main/docs/rules/ENAM0001.md#members-that-must-stay-public) is in the rule documentation. In the rare case where reflection needs `public` metadata on an internal type, a standard warning suppression records why. And unlike Sealant, there is no second fix or comment marker: making a class inheritable is a valid design choice, whereas a public member of an internal type is not.

Enamel is a coating that gives a surface a deliberate finish. If Sealant closes a type to inheritance, Enamel finishes its surface. It is not a new idea; it is the same idea in a package that does one job. That is the point.

### Try it

Install the package. For example, with the .NET CLI:

```shell
dotnet add package Enamel
```

The warning then appears in any IDE that supports .NET source code analysis, once it reloads the project. On the command line, it appears on the next build.

## What's next

Enamel [1.0.0](https://www.nuget.org/packages/Enamel/1.0.0) is out. For feedback, it's usually best to start a [discussion](https://github.com/adamralph/code-analysis/discussions), but you can also [report a bug](https://github.com/adamralph/code-analysis/issues/new?template=bug_report.md) or [request a feature](https://github.com/adamralph/code-analysis/issues/new?template=feature_request.md) directly.

Enamel is the second package in [CodeAnalysis](https://github.com/adamralph/code-analysis), a collection of .NET source code analysis packages. Sealant was the first. More will follow. Probably.
