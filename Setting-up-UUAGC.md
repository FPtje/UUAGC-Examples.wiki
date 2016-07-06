This guide shows how to set up UUAGC with Cabal. The finished project can be found in the [pure example](https://github.com/FPtje/UUAGC-Examples/tree/master/examples/01-pure).

Below is a list of steps that need to be taken to get UUAGC to work.

# Cabal file
The [cabal file](https://github.com/FPtje/UUAGC-Examples/blob/master/examples/pure/uuagc-pure.cabal) requires some work to work with UUAGC. First, the `build-type` *must* be set to `Custom`. This is because UUAGC will need to compile AG files to Haskell files before those can be compiled to code. In a later step, we'll create a custom `Setup.hs` which takes care of this.

Secondly, all modules defined in AG files must be declared in the `other-modules` field of the cabal file. Keep this in mind when creating AG files.

Finally, `uuagc` and `uuagc-cabal` need to be added to the `build-depends`.

# Setup.hs
With a custom `build-type` in the cabal file, a custom `Setup.hs` must exist. Create this file in the same folder as the cabal file. In new projects and projects that previously had the `build-type` set to `Simple`, you can just copy paste this code into that `Setup.hs`:

```haskell
import Distribution.Simple (defaultMainWithHooks)
import Distribution.Simple.UUAGC (uuagcLibUserHook)
import UU.UUAGC (uuagc)

main :: IO ()
main = defaultMainWithHooks $
         uuagcLibUserHook uuagc
```

There will probably be some way of combining these "hooks" with other ones if your project already had a custom `Setup.hs`. That is beyond the scope of this guide.

# uuagc_options
A file called `uuagc_options` (without file extension) must exist in the same folder as the cabal file. This file contains the settings for each individual AG file, defining what the AG compiler must generate. [The example](https://github.com/FPtje/UUAGC-Examples/blob/master/examples/01-pure/uuagc_options) shows the syntax and some common options and shows how they apply to the AG files of the "pure" example. A list of options and their explanations can be found in the [Compiler flags](http://foswiki.cs.uu.nl/foswiki/HUT/AttributeGrammarManual#Compiler_flags) section of the UUAGC manual.

# Creating AG files
`.ag` files are named and placed as though they were `.hs` files. Like `.hs` files, the file name is the same as the name of the Module defined in the AG file. 

The syntax of AG files is complicated enough to warrant its own guide. For an extensive read on this, please see the [UUAGC manual](http://foswiki.cs.uu.nl/foswiki/bin/view/HUT/AttributeGrammarManual) (specifically, sections `Language Constructs`, `Auto-generated rules` and the examples in the `Getting Started` section) and take a look at the AG files in the [pure example](https://github.com/FPtje/UUAGC-Examples/tree/master/examples/01-pure/src/AG).

Remember to place all modules defined by AG files in the `other-modules` field of the cabal file.

# Summary
Using UUAGC in your cabal project requires changes in your cabal file, a custom `Setup.hs`, a file called `uuagc_options` and of course, AG files. Running `cabal build` when this is all done should give you a project that compiles without errors.