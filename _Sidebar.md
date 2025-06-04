## Resources

### Presentation
- [Slides](https://docs.google.com/presentation/d/1z-JDtOH-OGH_ZzkeN_d0fsce80atdxIvsxuSVGF-WEI/edit?slide=id.p#slide=id.p)

### Liquid Haskell
 - [Liquid Haskell main page](https://ucsd-progsys.github.io/liquidhaskell/)
 - [Refinement Types in Haskell](https://dl.acm.org/doi/10.1145/2628136.2628161)
 - [Refinement Reflection in Haskell](https://dl.acm.org/doi/10.1145/3158141)
 - [Liquid Haskell presentation](https://goto.ucsd.edu/~nvazou/presentations/facebook2016/01-index.html)

 ### SMT solvers
 - [SMT-LIB](https://smt-lib.org/index.shtml)
 - [Theories of z3](https://theory.stanford.edu/~nikolaj/programmingz3.html#sec-theories) 
 - [CVC5 online](https://cvc5.github.io/app/#temp_9063c7e8-a8ec-4ca6-acd6-8a6286021401)
 - [CDCL(T): SMT solver algorithm](https://users.aalto.fi/~tjunttil/2020-DP-AUT/notes-smt/lazy.html)
 - [Combining theories: Nelson-Oppen](docs/nelson_oppen_techniques.pdf)
 - [AWS use case of SMTs: billion smt queries a day](https://www.amazon.science/blog/a-billion-smt-queries-a-day)
 - Convert CVC5 proofs to dot: on [CVC5 online](https://cvc5.github.io/app/#temp_9063c7e8-a8ec-4ca6-acd6-8a6286021401) you can set the options
`(set-option :produce-proofs true)` and 
`(set-option :proof-format-mode dot)`
to get proofs in dot format and then visualize it as a diagraph using [this link](https://dreampuf.github.io/GraphvizOnline/?engine=dot).

### Lean integrations
 - lean-smt: [repo](https://github.com/ufmg-smite/lean-smt), [paper](https://arxiv.org/abs/2505.15796)

 - [lean-auto](https://github.com/leanprover-community/lean-auto)
