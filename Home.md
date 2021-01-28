# Welcome to the ruleEvaluatorService wiki!

```mermaid
graph LR
A[Square Rect] -- Link text --> B((Circle))
A --> C(Round Rect)
B --> D{Rhombus}
C --> D

G1 -- AND --> G11
G1 -- AND --> G12
G11 -- OR--> P1
G11 -- OR--> P2
G12 -- AND --> P3
G12 -- AND --> P4

```