# Förklarbar maskininlärning för predikation av kundbortfall

Detta projekt syftar till att utveckla en maskininlärningslösning som kan förutsäga kundbortfall (churn) samt förklara vilka faktorer som driver dessa beslut. Fokus ligger på att bygga en reproducerbar ML-pipeline med tydlig koppling mellan modellresultat och affärsbeslut.

Kundbortfall är ett kostsamt problem för många företag.
Målet med detta projekt är att besvara följande frågor:
* Kan vi förutsäga vilka kunder som riskerar att lämna?
* Vilka variabler påverkar risken mest?
* Hur kan dessa insikter anvöndas för beslutsstöd?

## Data
Datakälla: 
Antal observationer:
Antal variabler:
Målvariabel: Churn (0 = stannar, 1 = lämnar)

Databehandling
* Hantering av saknade värden
* Kodning av kategoriska variabler
* Skalning av numeriska variabler
* Feature engineering

## Metod och Modellering
Baseline-modell
* Logisk regression
* Används för jämförelse och tolkbarhet

Avancerade modeller
* Random Forest
* XGBoost / LightGBM

Modellutverdering
* Cross-validation
* ROC-AUC
* Precision, Recall, F1-score
* Confusion Matrix

## Förklarbar AI
För att säkerställa att modellen är tolkbar används SHAP:
* Global feature importance
* Lokala förklaringar för enskilda prediktioner
* Identifiering av potentiella bias
Detta möjliggör förståelse för varför modellen fattar sina beslut

## Resultat
Bästa modell: 
ROC-AUC: 
Viktigaste faktorer för churn:
* Faktor 1
* Faktor 2
* Faktor 3

Affärsinsikter

## Implementering
Projektet är uppdelat i modulär Python-kod för att efterlikna en produktionsmiljö.
Modellen exponeras som en enkel API-tjänst med FastAPI.

## Begränsningar
* Datasetet är statiskt och representerar inte realtidsdata
* Ingen automatisk reträning
* Begränsad domänkunskap

## Framtida förbättringar
* Modellövervakning (drift detection)
* Feature store
* Automatisk reträning
* Deployment i molnmiljö
* Utökad fairness-analys

## Teknikstack
* Python
* pandas, numpy
* scikit-learn
* XGBoost / LightGBM
* SHAP
* FastAPI

## Författare
Namn: Vilma Lindroth
Utbildning: AI & ML-utvecklare
Kontakt [LinkedIn / GitHub]
