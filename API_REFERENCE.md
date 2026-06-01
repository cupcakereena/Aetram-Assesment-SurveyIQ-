# SurveyIQ API Reference

## Swagger UI
- Swagger is available when the backend is running at:
  - `http://localhost:5071/swagger`
  - `http://localhost:5071/swagger/index.html`

## Notes
- SQL deployment bundle is included at `Assessment/SurveyIQ/Database/SurveyIQDeployment.sql` and `Assessment/SurveyIQ/Database/SurveyIQSchema.sql`.
- When SQL Server is unavailable, selected endpoints fall back to demo response data so the API remains usable for frontend workflows and testing.

## Health Check
- `GET /api/health`
  - Response: `{ status: "ok", timestamp: "..." }`

## Jobs API
- `GET /api/jobs`
  - Returns open jobs.

- `GET /api/jobs/{id}`
  - Returns details for a single job by ID.

- `POST /api/jobs/verify-candidate`
  - Body:
    ```json
    {
      "email": "candidate@example.com",
      "phone": "1234567890"
    }
    ```
  - Response: `{ verified: true/false }`

- `POST /api/jobs/apply`
  - Body:
    ```json
    {
      "jobId": 1,
      "candidateId": 0,
      "fullName": "Jane Doe",
      "email": "jane.doe@example.com",
      "phone": "1234567890",
      "resumeText": "Work history and skills...",
      "sourceFileName": "resume.pdf",
      "skills": [
        {
          "skillId": 5,
          "skillName": "JavaScript",
          "skillLevel": "Intermediate"
        }
      ]
    }
    ```
  - Response: `{ message: "Application submitted successfully." }`

- `POST /api/jobs/parse-resume`
  - Body:
    ```json
    { "resumeText": "..." }
    ```
  - Response includes `summary`, `skills`, and `recommendedRoles`.

## Skills API
- `GET /api/skills/search?q={term}`
  - Returns matching skills from the database.

- `POST /api/skills/parse-resume`
  - Body:
    ```json
    { "resumeText": "..." }
    ```
  - Response includes `summary`, `skills`, and `recommendedRoles`.

## Authentication API
- `POST /api/auth/candidate-signup`
  - Body:
    ```json
    {
      "fullName": "Jane Doe",
      "email": "jane.doe@example.com",
      "phone": "1234567890",
      "password": "SecurePassword123!"
    }
    ```

- `POST /api/auth/candidate-login`
  - Body:
    ```json
    {
      "email": "jane.doe@example.com",
      "password": "SecurePassword123!"
    }
    ```
  - Response:
    ```json
    {
      "token": "<jwt-token>",
      "expiresAt": "2026-06-01T...Z",
      "data": {
        "id": 1,
        "email": "jane.doe@example.com",
        "fullName": "Jane Doe",
        "role": "candidate"
      }
    }
    ```

- `POST /api/auth/admin-login`
  - Body:
    ```json
    {
      "email": "admin@surveyiq.com",
      "password": "AdminPass123!"
    }
    ```
  - Response:
    ```json
    {
      "token": "<jwt-token>",
      "expiresAt": "2026-06-01T...Z",
      "data": {
        "id": 0,
        "email": "admin@surveyiq.com",
        "role": "admin",
        "fullName": "SurveyIQ Admin"
      }
    }
    ```
  - Note: Admin tokens are now JWT-signed for Swagger-authorized admin access.


- `POST /api/auth/forgot-password/send-otp`
  - Body: any JSON object is accepted.

- `POST /api/auth/forgot-password/verify-otp`
  - Body: any JSON object is accepted.

- `POST /api/auth/forgot-password/reset`
  - Body: any JSON object is accepted.

## JWT Authorization
- The backend is configured to use JWT bearer authentication.
- After logging in via `/api/auth/candidate-login` or `/api/auth/admin-login`, include the returned token in the `Authorization` header for protected requests.
- Header example:
  ```http
  Authorization: Bearer <token>
  ```
- Swagger will expose an `Authorize` button for Bearer token entry once the backend is running.
- Protected admin and candidate endpoints will require a signed JWT token.

## Creator Accounts API
- `GET /api/creators`
  - Returns creator/account records.

- `POST /api/creators`
  - Body:
    ```json
    {
      "fullName": "Creator Name",
      "email": "creator@example.com",
      "isActive": true
    }
    ```

- `PUT /api/creators/{id}`
  - Body:
    ```json
    {
      "fullName": "Updated Name",
      "email": "updated@example.com",
      "isActive": false
    }
    ```

- `DELETE /api/creators/{id}`
  - Deletes a creator account by ID.

## Analytics API
- `GET /api/analytics/performance`
  - Returns assessment performance data.

- `GET /api/analytics/domain-leaderboard`
  - Returns grouped performance by domain.

- `GET /api/analytics/shortlist?count={number}`
  - Example: `GET /api/analytics/shortlist?count=10`

## Survey API
- `GET /api/survey/list`
  - Returns all surveys and survey metadata.

- `GET /api/survey/{id}`
  - Returns survey details, questions, and options.

- `GET /api/survey/analytics/{id}`
  - Returns analytics summary for a single survey.

- `GET /api/survey/responses`
  - Returns completed survey response summaries across surveys.
  - Supports `?surveyId={id}` to filter results by a single survey.
  - Example: `GET /api/survey/responses?surveyId=1`
  - Response fields include:
    - `SurveyId`, `SurveyTitle`, `CandidateId`, `CandidateName`, `Rating`, `Feedback`, `Suggestions`, `SubmittedDate`

- `POST /api/survey/create`
  - Body: standard survey creation payload.

- `POST /api/survey/assign`
  - Body: standard survey assignment payload.

- `POST /api/survey/submit`
  - Body: standard survey submission payload.

## Reports API
- `GET /api/reports/summary`
  - Returns totals for jobs, candidates, applications, and assessments.

- `GET /api/reports/export/{format}`
  - Supported formats: `json`, otherwise returns CSV.
  - Example: `GET /api/reports/export/json`
  - Example: `GET /api/reports/export/csv`

## Assessment & Quiz Management API
- `POST /api/assessments`
  - Body:
    ```json
    {
      "title": "UI Developer Test",
      "domainId": 1,
      "category": "Technology",
      "type": "Quiz",
      "questionsCount": 25,
      "durationMinutes": 45,
      "isActive": true
    }
    ```
  - Response: `{ success: true, data: 1234 }`

- `POST /api/assessments/allocate`
  - Body:
    ```json
    {
      "candidateId": 101,
      "assessmentId": 1234,
      "scheduledDate": "2026-06-01T10:00:00Z",
      "expiryDate": "2026-06-01T11:00:00Z",
      "timeLimitMinutes": 45,
      "instructions": "Complete within the time limit.",
      "allocatedBy": 1
    }
    ```

- `POST /api/assessment/autosave`
  - Body:
    ```json
    {
      "candidateId": 101,
      "answers": { "0": 1, "1": [0, 2] },
      "remaining": 1200
    }
    ```
  - Response: `{ success: true, message: "Autosave recorded." }`

## Candidate Assessment & Feedback API
- `POST /api/log-violation`
  - Body:
    ```json
    {
      "candidateId": "demo",
      "event": "Tab Switch",
      "timestamp": "2026-06-01T05:00:00Z",
      "violations": 1
    }
    ```

- `POST /api/feedback/submit`
  - Body:
    ```json
    {
      "candidateId": 101,
      "rating": 5,
      "feedback": "Great experience",
      "suggestions": "Add more sample questions"
    }
    ```

## Interview & Admin API
- `POST /api/interview/shortlist-invite`
  - Body:
    ```json
    {
      "candidates": [
        {
          "name": "Jane Doe",
          "score": 88,
          "email": "jane.doe@example.com",
          "meetingLink": "https://meet.example.com"
        }
      ],
      "message": "Congratulations! You have been shortlisted."
    }
    ```

- `POST /api/settings/save`
  - Body:
    ```json
    {
      "company": "SurveyIQ",
      "timezone": "Asia/Kolkata"
    }
    ```

- `PATCH /api/{entity}/status`
  - Example: `PATCH /api/quiz/status`
  - Body:
    ```json
    {
      "id": 12,
      "status": true
    }
    ```
  - Response: `{ success: true, message: "quiz status updated successfully." }`

## Notes
- Swagger UI is enabled by default and will expose all registered controller routes.
- The backend must be running to access Swagger and the API endpoints.
- If the app runs on a different port, use that port instead of `5071`.
