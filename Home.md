# Ultimate Goal
Identify text by define a single or multiple criteria with ML at Scale

# Product Vision Story
- Platform as a Service
- User can choose model method
- User can create, update, delete model
- User can combine multiple model

# MVP
- Naive Bayes model
- Identify Alcohol product in Tokopedia
- Set as library not a service
- Use DB to store model
- Has default CSV on prior
- Load test, target 1000rps

## MVP Flow
Two exported method, Init & Identify:
```
InitIdentifier()
```
**Input**
- Custom sanitize text - sanitize choice, used at load & identify
- Model ID - defined in DB
- Postgre Credential - priority 1
- File CSV - priority 2
- Return Error if no file or postgre cred chosen
**Outputs**
- Client
- Error
```
Client.Identify()
```
**Inputs**
- Text
**Output**:
- Bool
- Score
- Error


# V1
CRUD Model
Display a dashboard
Performance log