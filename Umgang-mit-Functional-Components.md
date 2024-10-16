Vision: Die internen WebComponents durch Functional Components ersetzen.

Ziel: Performance, Robustheit

Glossar:
- FC - Functional Component
- WC - Interne Web Components ohne Shadow-Root
- SR - Web Components mit Shadow-Root

Argumentation:
- das Refactoring darf keine Breaking Changes verursachen (außer Styleing, eigene Themes managen wir, neue Minor)
- ein FC darf keine WCs beinhalten
- nicht alle WC-Komponenten können einfach durch FC-Komponenten abgelöst werden (z.B. KolIcon wegen der Fonts)
- FC haben grundsätzlich keine States -> somit kein Einfluss auf Rendering / kein First-Rendering möglich / kein LifeCycle / keine SideEffects
- State-Handling muss bei FC auf Ebende der WebComponents verlagert werden.
- Bedingte Slots funktionieren nur in SR-Comp

Vorgehen:
- WCs identifizieren, die wirklich in ihrer Art stateless sind
- Alert-Ticket muss gelöst werden
  - https://github.com/public-ui/kolibri/blob/f89a60c8d4ed63eeb023f265f1ab92e801b4236a/packages/components/src/components/span/component.tsx#L55

Abstimmung:
- Stateless WCs sollten durch FC ersetzt werden: einstimmig

Regeln:
- Prop-Type für die FC sollte weitesgehend durch Prop* zusammengesetzt werden: https://github.com/public-ui/kolibri/blob/f89a60c8d4ed63eeb023f265f1ab92e801b4236a/packages/components/src/schema/props/label.ts#L78C13-L78C23
