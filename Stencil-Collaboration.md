Main points - https://github.com/public-ui/kolibri/issues/7888

- [x] Stencil up2date `>2.40`
- [x] React 19
- [ ] kein Output-Target-Fork (Adapter) mehr
  - [ ] Tag-Name-Replacer
- [ ] generic types - https://github.com/stenciljs/core/pull/3488 (@deleonio)

Requirements

- `v3` bleibt erstmal so
- `v4` neustes Stencil und Output-Targets (BREAK CHANGE, wenn Tag-Name-Replacer verlieren)

Steps

1. [KoliBri] Output-Targets auf Stencil-Default umstellen (Tag-Name-Replacer fehlt vorrübergehen). Unser Mono-Repo soll ohne Tag-Name vollständig funktionieren- Ticket https://github.com/public-ui/kolibri/issues/8021
1. [Stencil/KoliBri] Tag-Name-Replacer in Stencil integrieren 
1. [Stencil/KoliBri] Generic Types PR Konflikte und Funktion fixen - PR https://github.com/ionic-team/stencil/pull/3488

- [ ] SSR und React 19 könnte sich automatisch ergeben.

---

On this page we document our collaboration activities with StencilJs

- [feat: add type parameters to class name](https://github.com/ionic-team/stencil/pull/3488)
- [feat: we can rename web component tag names at runtime](https://github.com/public-ui/stencil-ds-output-targets)
- feat: we will render our components server side (in progress)
- [feat: react 19 support](https://github.com/public-ui/kolibri/issues/7170) (in progress)
  - https://github.com/public-ui/kolibri/pull/7182
  - https://github.com/public-ui/kolibri/pull/7183
- [feat: angular 19 support](https://github.com/public-ui/kolibri/issues/7112) (in progress)