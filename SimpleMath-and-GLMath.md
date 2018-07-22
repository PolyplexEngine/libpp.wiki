## What is simplemath and GLMath?
libpp ships with 2 choices for math handling, the simpler constructed simplemath and the more advanced, but less userfriendly for beginners GLMath. Where simplemath tries to use minimal code generation to keep auto completion working, GLMath utilizes alot of code generation to add advanced features, mirroring OpenGLs GLSL language features.

## What am I using?
By default, libpp uses simplemath compared to glmath, to change to glmath set the libpp configuration in dub to `glmath`.

## Is GLMath deprecated?
No, GLMath is just an alternative for power users.

## What features does GLMath have?
TODO

## What features does SimpleMath have?
Basic features you'd find in frameworks like XNA, aswell support for auto completion, and some of the non-intrusive featureset of GLMath.
SimpleMath also currently supports doing operations on the components of vectors and quaternions more fluently.