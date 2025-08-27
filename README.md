# 🚀 AWS Lambda with API Gateway and Canary Deployment

## 📌 Project Overview
This project demonstrates how to use **AWS Lambda** with **API Gateway** and implement **Canary Deployments** for version-based traffic splitting.  

- **Version 1 (Production):** "This is deployment version" (default public access)  
- **Version 2 (Testing):** "This is testing version" (canary, 50% traffic)  
- **Version 3 (Development):** "This is development version" (future usage)  

---

## 🏗️ Architecture
```mermaid
flowchart TD
    Browser[🌐 Browser / Client] --> |Invoke URL| APIGateway[Amazon API Gateway]
    APIGateway --> |Invoke Lambda| Lambda[AWS Lambda Function]
    Lambda --> V1[Version 1 - Deployment]
    Lambda --> V2[Version 2 - Testing]
    Lambda --> V3[Version 3 - Development]

    APIGateway -. Canary 50/50 Split .-> V1
    APIGateway -. Canary 50/50 Split .-> V2
```

---

## 🚀 Features
- Serverless architecture using **AWS Lambda (Python)**.  
- Multiple Lambda versions for **Prod, Test, Dev** environments.  
- API Gateway integration with **Canary Release** (50-50 traffic split).  
- Public access to Prod version, controlled Canary access for testing.  
- Scalable, cost-effective, and easy to maintain.  

---

## ⚙️ Steps to Reproduce
1. Create a Lambda function (Python runtime).  
2. Publish **Version 1, 2, 3** with different messages.  
3. Setup **API Gateway → Method → Integration → Lambda function**.  
4. Configure **Canary settings** in API Gateway for version 2 testing (50-50).  
5. Deploy API and test with **Invoke URL** in browser.  

---

## 📂 Project Structure
```
.
├── lambda_code/
│   ├── version1.py   # Deployment version
│   ├── version2.py   # Testing version
│   └── version3.py   # Development version
├── README.md
```

---

## 🔗 Example Invoke URL
```
https://<api-id>.execute-api.<region>.amazonaws.com/prod
```

---

## ✅ Future Enhancements
- Automate deployments with **AWS SAM / CDK**.  
- Add CI/CD pipelines using **GitHub Actions**.  
- Integrate with **DynamoDB** for persistence.  
- Add monitoring with **CloudWatch Dashboards**.  

---

## 📸 Sample Output
**Version 1 Response (Prod):**
```json
"This is deployment version"
```

**Version 2 Response (Testing via Canary):**
```json
"This is testing version"
```

**Version 3 Response (Dev):**
```json
"This is development version"
```

---

## 🏆 Author
Developed by **Prafull Sonawane** ✨  
