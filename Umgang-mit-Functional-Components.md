Vision: Die internen WebComponents durch Functional Components ersetzen.

Ziel: Performance, Robustheit

Glossar:
- FC - Functional Component
- WC - Interne Web Components ohne Shadow-Root
- SR - Web Components mit Shadow-Root

Argumentation:
- ein FC darf keine WCs beinhalten
- nicht alle WC-Komponenten können einfach durch FC-Komponenten abgelöst werden (z.B. KolIcon wegen der Fonts)
- FC haben grundsätzlich keine States -> somit kein Einfluss auf Rendering / kein First-Rendering möglich / kein LifeCycle / keine SideEffects
- State-Handling muss bei FC auf Ebend der WebComponents verlagert werden.
- Bedingte Slots funktionieren nur in SR-Comp

Vorgehen:
- WCs identifizieren, die wirklich in ihrere Art stateless sind
- Alert-Ticket muss gelöst werden
  - 
