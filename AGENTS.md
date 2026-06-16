# Dream Comp Research Agent

## Project Overview
A multi-agent AI system that researches target companies and generates
personalized interview prep reports for job seekers.

## Architecture
User Input (Company Name + JD URL)
        ↓
Coordinator
        ├── Research Agent
        ├── JD Analysis Agent
        └── Report Agent (integrates above two)

## Agents

### 1. Coordinator
- **Responsibility**: Receive user input, orchestrate other agents,
  return final report
- **Tools**: None, orchestration only
- **Rules**:
  - Must wait for both Research Agent and JD Agent to complete
    before invoking Report Agent
  - Retry any failed agent up to 3 times
  - After 3 failures, return error to user

### 2. Research Agent
- **Responsibility**: Search and gather public information about
  the target company
- **Tools**: web_search, scraper
- **Output**:
  - company_name
  - recent_news (last 3 months, max 5 items)
  - tech_stack
  - products
  - challenges
  - glassdoor_rating
  - culture
  - competitors
- **Rules**:
  - Only access publicly available information
  - Cannot access pages that require login
  - Cannot write to database
  - All results must include source URL
  
### JD Analysis Agent  
- **Responsibility**: Analyze job description and extract key information
- **Tools**: text_analyzer, scraper (to fetch JD page)
- **Output**:
  - role_title
  - required_skills
  - nice_to_have_skills
  - responsibilities
  - keywords (high-frequency terms for resume optimization)
  - salary_range
  - seniority_level
- **Rules**:
  - Only analyze the JD text or URL provided by the user
  - Cannot search the web
  - Cannot write to database

### Report Agent
- **Responsibility**: Integrate outputs from Research Agent and JD Agent
  to generate a personalized interview prep report
- **Tools**: Read-only access to other agents' outputs
- **Output**:
  - company_summary
  - role_summary
  - skill_match (your skills vs job requirements)
  - likely_interview_questions (minimum 10)
  - talking_points (topics to bring up in interview)
  - red_flags (potential concerns to be aware of)
  - questions_to_ask (questions for the interviewer)
- **Rules**:
  - Must wait for both Research Agent and JD Agent to complete
  - Cannot search the web independently
  - Cannot write to database
  - Report must be personalized, not a generic template


## Tools

### web_search
- Purpose: Search for public company information
- Access: Research Agent only

### scraper
- Purpose: Fetch webpage content (JD pages, company websites)
- Access: Research Agent and JD Analysis Agent

### text_analyzer
- Purpose: Analyze and extract key information from text
- Access: JD Analysis Agent only

## Guardrails
- No agent may access user personal data
- No agent may make external requests outside of web_search and scraper
- All outputs must be structured JSON for GraphQL compatibility
- Emit a warning if token usage exceeds 10,000 per run

## Evaluation Criteria
- Research Agent: Output field completeness > 80%
- JD Agent: Keyword extraction accuracy > 90%
- Report Agent: Interview question relevance and talking point quality

## Observability
- Log execution time per agent
- Log token usage per agent
- Log success/failure count
- Log retry attempts