# Valorisation d'Air Liquide par la méthode DCF

**Combien vaut Air Liquide si l'on actualise ses flux de trésorerie futurs ?**

J'ai construit un modèle DCF complet sous Excel : des comptes 2025 publiés jusqu'à une valeur théorique par action, avec une analyse de sensibilité.

## Résultat du scénario central

| Élément | Valeur |
|---|---|
| Valeur d'entreprise | 75,1 Md€ |
| Dette nette (fin 2025) | 8,4 Md€ |
| Valeur des capitaux propres | 66,7 Md€ |
| **Valeur théorique par action** | **≈ 115 €** |
| Cours de référence au 31/12/2025 | 160,26 € |
| Part de la valeur terminale | 80 % de la valeur d'entreprise |

## Méthode

1. **Base 2025** : chiffre d'affaires, résultat opérationnel courant, amortissements, investissements et dette nette publiés par Air Liquide.
2. **Prévisions 2026 – 2030** : croissance du CA de 3,5 % à 4,5 %, marge opérationnelle de 20,9 % à 21,5 %, capex de 14 % à 13 % du CA.
3. **Flux de trésorerie disponibles (FCFF)** = EBIT × (1 – impôt) + amortissements – capex – variation du BFR.
4. **WACC ≈ 7,0 %**, construit avec le MEDAF (taux sans risque 3 %, bêta 0,8, prime de risque 5,5 %) et un coût de la dette de 3,5 % avant impôt.
5. **Valeur terminale** avec le modèle de Gordon-Shapiro, croissance à l'infini de 2 %.
6. **Passage à la valeur par action** : valeur d'entreprise – dette nette, divisée par le nombre d'actions.

## Sensibilité : valeur par action (€)

| WACC \ g | 1,5 % | 2,0 % | 2,5 % |
|---|---|---|---|
| 6,0 % | 132 | 148 | 169 |
| 6,5 % | 118 | 130 | 145 |
| **7,0 %** | 105 | **115** | 127 |
| 7,5 % | 95 | 103 | 113 |
| 8,0 % | 87 | 93 | 101 |

**Ce que j'en retiens :** un point de WACC en plus ou en moins fait varier la valeur de plus de 30 %. Le cours de bourse de fin 2025 (160 €) n'est atteint qu'avec des hypothèses plus favorables, par exemple un WACC proche de 6 %. Le marché valorise donc la stabilité d'Air Liquide plus que mon scénario prudent.

## Contenu du dépôt

| Fichier | Description |
|---|---|
| `Air_Liquide_Modele_DCF.xlsx` | Hypothèses, prévisions, valorisation, sensibilité et tableau de bord |
| `Air_Liquide_Rapport_Valorisation_DCF.pdf` | Rapport de valorisation |
| `Air_Liquide_Presentation_DCF.pdf` | Présentation (12 slides) |

## Outils

Excel, PowerPoint

## Limites

Projet personnel. Les hypothèses de prévision, le WACC et la croissance à l'infini sont des choix pédagogiques, pas des prévisions d'Air Liquide. Le résultat n'est ni un objectif de cours ni une recommandation d'investissement. Le modèle simplifie le BFR, la fiscalité, le nombre d'actions et ne traite pas en détail les minoritaires ni les engagements de retraite.

**Sources :** Air Liquide, résultats annuels 2025 et Document d'enregistrement universel 2025.

---

Alicia Sellam · Master 1 Programme Grande École, Excelia (Paris)
