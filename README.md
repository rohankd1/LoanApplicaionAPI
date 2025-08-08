The Loan Application Service is a WSO2 Synapse proxy service that automates loan application
processing by evaluating risk levels and determining eligibility based on applicant's financial data.

Loan Application Service Flow Explanation
Your loan application service follows this processing flow:

1. Request Validation
Service receives XML loan application with applicantId, amount, and income
Validates that all required fields are present
If validation fails → Returns error response and stops processing
2. Data Extraction
Extracts applicant details into context properties:
applicantId (string)
amount (numeric)
income (numeric)
3. Risk Assessment (RiskScoreProcessor sequence)
Calculates debt-to-income ratio: amount ÷ income
Assigns risk level based on ratio:
High Risk: ratio > 5
Medium Risk: ratio > 3 (but ≤ 5)
Low Risk: ratio ≤ 3
Sets riskLevel property
4. Eligibility Check (EligibilityChecker sequence)
Income Assessment:

Income > 50,000 → eligibility = "Approved"
Income ≤ 50,000 → eligibility = "ManualReview"
Final Decision Logic:

High Risk → finalDecision = "Rejected"
Medium Risk + Approved → finalDecision = "ManualReview"
All other cases → finalDecision = "Approved"
5. Response Generation
Creates XML response with:
Original applicant ID
Calculated risk level
Eligibility status
Final loan decision
6. Error Handling
Any processing errors trigger the fault sequence
Returns structured error response with details
Key Business Rules:

High-risk applications are automatically rejected
Low-income applicants require manual review regardless of risk
Only low/medium risk with sufficient income gets auto-approval
The service processes applications sequentially through risk assessment and eligibility checking to make automated loan decisions.
