# CLAUDE.md - AI Assistant Guide for AI-Sales-Agent

## Project Overview

**AI-Sales-Agent** is a Sales AI Agent designed to reduce a salesperson's daily workload by 25-30%. The tool empowers sales teams to focus more on closing deals and less on administrative tasks, making the entire sales process faster, smarter, and more efficient.

### Project Status
- **Stage**: Early Development / Proof of Concept Complete
- **Repository**: AlexDeedee/AI-Sales-Agent
- **Primary Branch**: `main`

---

## Codebase Structure

### Current Structure
```
AI-Sales-Agent/
├── README.md           # Project overview and description
├── CLAUDE.md          # This file - AI assistant guide
└── .git/              # Git repository metadata
```

### Expected Future Structure
As this project develops, the following structure is anticipated:

```
AI-Sales-Agent/
├── src/                      # Source code
│   ├── agents/              # AI agent implementations
│   ├── services/            # Business logic and services
│   ├── integrations/        # External service integrations (CRM, email, etc.)
│   ├── utils/               # Utility functions and helpers
│   └── config/              # Configuration files
├── tests/                   # Test files
│   ├── unit/               # Unit tests
│   ├── integration/        # Integration tests
│   └── e2e/                # End-to-end tests
├── docs/                    # Documentation
├── scripts/                 # Build and deployment scripts
├── .env.example            # Environment variable template
├── package.json            # Node.js dependencies (if applicable)
├── requirements.txt        # Python dependencies (if applicable)
└── README.md               # Project documentation
```

---

## Technology Stack (Anticipated)

Based on the project goals, the following technologies are likely to be used:

### Core Technologies
- **AI/ML Framework**: OpenAI API, Anthropic Claude API, or similar LLM providers
- **Backend**: Python (FastAPI/Flask) or Node.js (Express/NestJS)
- **Database**: PostgreSQL, MongoDB, or similar for data persistence
- **Queue/Job Processing**: Celery, Bull, or similar for background tasks

### Integrations
- **CRM Systems**: Salesforce, HubSpot, Pipedrive
- **Email**: Gmail API, Outlook API
- **Calendar**: Google Calendar, Microsoft Calendar
- **Communication**: Slack, Microsoft Teams

### DevOps
- **Containerization**: Docker
- **CI/CD**: GitHub Actions
- **Cloud**: AWS, GCP, or Azure
- **Monitoring**: Sentry, DataDog, or similar

---

## Development Workflows

### Branch Strategy
- **Main Branch**: `main` - production-ready code
- **Feature Branches**: `claude/claude-md-mkpyvg8zbkrv6y54-6NW8U` or similar for development
- **Naming Convention**: `claude/<descriptive-name>-<session-id>`

### Git Workflow
1. **Create Feature Branch**: Branch from `main` for new features
2. **Develop**: Make changes on the feature branch
3. **Commit**: Use clear, descriptive commit messages
4. **Push**: Push to remote using `git push -u origin <branch-name>`
5. **Pull Request**: Create PR against `main` when ready
6. **Review**: Code review before merging
7. **Merge**: Merge to `main` after approval

### Commit Message Guidelines
- Use present tense: "Add feature" not "Added feature"
- Be descriptive but concise
- Reference issues when applicable: "Fix #123: Resolve email parsing error"
- Examples:
  - `Add CRM integration for Salesforce`
  - `Implement email automation agent`
  - `Fix: Resolve API rate limiting issue`
  - `Refactor: Improve error handling in agent service`

---

## Key Conventions

### Code Style
- **Consistency**: Follow existing code style in the project
- **Naming**:
  - Functions/Methods: `camelCase` (JS/TS) or `snake_case` (Python)
  - Classes: `PascalCase`
  - Constants: `UPPER_SNAKE_CASE`
  - Files: `kebab-case` or `snake_case` based on language
- **Comments**: Write self-documenting code; add comments only for complex logic
- **Documentation**: Use JSDoc, docstrings, or equivalent for public APIs

### Security Best Practices
- **API Keys**: Never commit API keys or secrets; use environment variables
- **Input Validation**: Always validate and sanitize user inputs
- **Authentication**: Implement proper authentication and authorization
- **Data Privacy**: Handle customer data with care; comply with GDPR/privacy laws
- **Rate Limiting**: Implement rate limiting for external API calls
- **Error Handling**: Don't expose sensitive information in error messages

### AI Agent Development Guidelines
1. **Prompt Engineering**:
   - Store prompts in separate configuration files
   - Version control prompt templates
   - Use clear, specific instructions
   - Include examples in prompts when helpful

2. **Error Handling**:
   - Gracefully handle API failures
   - Implement retry logic with exponential backoff
   - Log errors comprehensively
   - Provide meaningful user feedback

3. **Testing**:
   - Mock external API calls in tests
   - Test edge cases and error scenarios
   - Validate AI responses meet quality standards
   - Performance test for latency and throughput

4. **Monitoring**:
   - Log all AI agent interactions
   - Track success/failure rates
   - Monitor API usage and costs
   - Set up alerts for anomalies

---

## Sales Agent Specific Patterns

### Core Functionality Areas

#### 1. Lead Management
- **Automated lead qualification**: Score and prioritize leads
- **Lead enrichment**: Gather additional data from public sources
- **Lead assignment**: Route leads to appropriate sales reps

#### 2. Email Automation
- **Personalized outreach**: Generate customized emails
- **Follow-up sequences**: Automated follow-up scheduling
- **Response handling**: Parse and categorize email responses

#### 3. Meeting Scheduling
- **Calendar integration**: Find available time slots
- **Meeting preparation**: Generate briefings and talking points
- **Follow-up tasks**: Create post-meeting action items

#### 4. CRM Management
- **Data entry automation**: Update CRM with call notes, emails
- **Pipeline updates**: Track deal progress automatically
- **Reporting**: Generate sales reports and insights

#### 5. Research & Intelligence
- **Company research**: Gather intel on prospects
- **Competitor analysis**: Track competitive landscape
- **News monitoring**: Alert on relevant company news

---

## Working with This Codebase

### For AI Assistants

When working on this codebase, follow these guidelines:

1. **Understand Before Changing**:
   - Always read existing code before making modifications
   - Understand the sales workflow and business logic
   - Consider the impact on user experience

2. **Maintain Simplicity**:
   - Avoid over-engineering
   - Don't add features beyond what's requested
   - Keep solutions focused and minimal
   - Only add error handling for realistic scenarios

3. **Prioritize Security**:
   - Validate all external inputs
   - Never log sensitive customer data
   - Use environment variables for secrets
   - Follow OWASP guidelines for common vulnerabilities

4. **Test Thoroughly**:
   - Write tests for new functionality
   - Ensure existing tests pass
   - Test integrations with external services
   - Validate AI responses are appropriate

5. **Document Decisions**:
   - Comment on non-obvious logic
   - Update documentation when changing behavior
   - Note any assumptions or limitations
   - Document API integrations and their requirements

### Common Tasks

#### Adding a New Integration
1. Create integration module in `src/integrations/`
2. Implement authentication flow
3. Add configuration to environment variables
4. Write integration tests
5. Document setup instructions
6. Add error handling and logging

#### Implementing a New Agent Feature
1. Define agent prompt and behavior
2. Create agent class/module in `src/agents/`
3. Implement input validation
4. Add response parsing logic
5. Write unit tests
6. Test with real API calls
7. Monitor performance and costs

#### Updating AI Prompts
1. Backup current prompt version
2. Test new prompt thoroughly
3. Compare outputs with previous version
4. Monitor quality metrics after deployment
5. Document changes and rationale

---

## Environment Variables

Expected environment variables (to be created):

```bash
# AI/LLM Configuration
OPENAI_API_KEY=your_openai_key
ANTHROPIC_API_KEY=your_claude_key
LLM_MODEL=gpt-4  # or claude-3-opus-20240229
MAX_TOKENS=4096
TEMPERATURE=0.7

# CRM Integration
SALESFORCE_CLIENT_ID=your_client_id
SALESFORCE_CLIENT_SECRET=your_client_secret
HUBSPOT_API_KEY=your_hubspot_key

# Email
EMAIL_PROVIDER=gmail  # or outlook
GMAIL_CLIENT_ID=your_gmail_client_id
GMAIL_CLIENT_SECRET=your_gmail_secret

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/salesagent
REDIS_URL=redis://localhost:6379

# Application
NODE_ENV=development
PORT=3000
LOG_LEVEL=info

# Security
JWT_SECRET=your_jwt_secret
ENCRYPTION_KEY=your_encryption_key
```

---

## Testing Strategy

### Test Pyramid
1. **Unit Tests** (70%): Test individual functions and classes
2. **Integration Tests** (20%): Test service integrations
3. **E2E Tests** (10%): Test complete user workflows

### Testing AI Components
- Use fixtures for consistent AI responses during tests
- Mock external API calls to LLM providers
- Test prompt variations and edge cases
- Validate output quality and format
- Monitor token usage and costs

### Running Tests
```bash
# Unit tests
npm test  # or pytest for Python

# Integration tests
npm run test:integration

# E2E tests
npm run test:e2e

# Coverage report
npm run test:coverage
```

---

## Deployment

### Pre-deployment Checklist
- [ ] All tests passing
- [ ] Environment variables configured
- [ ] API keys and secrets in secure storage
- [ ] Database migrations applied
- [ ] Performance testing completed
- [ ] Security review completed
- [ ] Documentation updated
- [ ] Monitoring and alerts configured

### Deployment Process
1. Run full test suite
2. Build application
3. Run database migrations
4. Deploy to staging environment
5. Run smoke tests
6. Deploy to production
7. Monitor logs and metrics
8. Verify critical functionality

---

## Monitoring & Observability

### Key Metrics to Track
- **Agent Performance**: Response time, success rate, quality scores
- **API Usage**: Request counts, error rates, token consumption
- **Business Metrics**: Leads processed, emails sent, meetings scheduled
- **System Health**: CPU, memory, database performance
- **Cost Metrics**: AI API costs, infrastructure costs

### Logging Standards
- Use structured logging (JSON format)
- Include correlation IDs for tracing
- Log levels: DEBUG, INFO, WARN, ERROR
- Never log sensitive data (PII, credentials)
- Aggregate logs in centralized system

---

## Troubleshooting

### Common Issues

#### AI Response Quality
- **Problem**: Inconsistent or low-quality responses
- **Solution**: Refine prompts, add examples, adjust temperature

#### API Rate Limits
- **Problem**: Hitting rate limits on external APIs
- **Solution**: Implement exponential backoff, request queuing, caching

#### Integration Failures
- **Problem**: CRM/Email integration not working
- **Solution**: Verify credentials, check API changes, review logs

#### Performance Issues
- **Problem**: Slow response times
- **Solution**: Add caching, optimize queries, scale infrastructure

---

## Resources

### Documentation
- Project README: `/README.md`
- API Documentation: `/docs/api.md` (when available)
- Architecture Docs: `/docs/architecture.md` (when available)

### External Resources
- OpenAI API Docs: https://platform.openai.com/docs
- Anthropic Claude Docs: https://docs.anthropic.com
- Salesforce API: https://developer.salesforce.com
- HubSpot API: https://developers.hubspot.com

---

## Contributing

### Code Review Guidelines
- Review for security vulnerabilities
- Check test coverage
- Verify documentation updates
- Ensure code style consistency
- Validate business logic correctness

### Pull Request Template
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] Manual testing completed

## Checklist
- [ ] Code follows project conventions
- [ ] Documentation updated
- [ ] No sensitive data exposed
- [ ] Environment variables documented
```

---

## Contact & Support

### Getting Help
- Check documentation first
- Search existing issues
- Create detailed bug reports
- Include logs and reproduction steps

### Reporting Security Issues
- Do NOT create public issues for security vulnerabilities
- Contact maintainers directly
- Provide detailed information about the vulnerability
- Allow time for patch before disclosure

---

## Future Roadmap

### Planned Features
- Advanced lead scoring with ML models
- Multi-channel communication (SMS, social media)
- Advanced analytics and reporting dashboard
- Team collaboration features
- Mobile application
- Voice AI for call assistance

### Technical Improvements
- Implement advanced caching strategies
- Add real-time collaboration features
- Enhance AI response quality with fine-tuning
- Optimize for scale (handle 10,000+ daily interactions)
- Add comprehensive audit logging

---

## Change Log

### 2026-01-22
- Initial CLAUDE.md creation
- Defined project structure and conventions
- Established development workflows
- Documented expected technology stack

---

**Last Updated**: 2026-01-22
**Document Version**: 1.0.0
**Maintained By**: AI Assistants & Development Team
