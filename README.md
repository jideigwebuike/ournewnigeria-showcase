# Our New Nigeria — Civic Technology Platform

## Project Overview

Our New Nigeria is a full-stack civic technology platform
developed to provide accessible civic information, public
participation tools and digital services.

Version 1 was successfully deployed to production on
December 8, 2026, following development, security hardening,
automated testing and production verification.

**Live application:** https://ournewnigeria.com

## Project Information

| Property | Details |
| --- | --- |
| Project type | Independent software development project |
| Industry | Civic technology |
| Development role | Full-Stack Developer |
| Production release | December 8, 2026 |
| Status | Deployed |
| Source code | Private repository |

## Core Features

### Nigerian Tax Calculator

- Interactive personal income tax calculations
- User input validation
- Responsive user interface
- Tax calculation unit tests

### Service Provider Directory

- Public Starlink installer directory
- Service provider information
- Publicly accessible service information

### Digital Petition System

- Public petition document presentation
- Authenticated endorsement workflows
- Endorsement withdrawal and re-endorsement
- Document version management
- Cryptographic document integrity verification
- Controlled petition publication lifecycle
- Immutable endorsement event history
- Database-level integrity enforcement

### Secure File Management

- Reusable file upload components
- Drag-and-drop functionality
- File type and size validation
- Image processing
- Authenticated upload endpoints
- File ownership verification
- Private file viewing
- File removal
- Temporary file lifecycle management
- Automated cleanup of expired uploads

### Authentication and Authorization

- Credentials-based authentication
- Google OAuth integration
- Email verification
- JWT-based sessions
- Role-based access controls
- Protected administrative routes
- Server-side authorization

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, Next.js, TypeScript, Tailwind CSS |
| Backend | Node.js, Next.js Server Actions, REST APIs |
| Database | PostgreSQL, Prisma ORM, Supabase |
| Authentication | Auth.js, JWT, OAuth |
| Media storage | ImageKit |
| Image processing | Sharp |
| Input validation | Zod |
| Automated testing | Vitest |
| Monitoring | Sentry |
| Hosting | Vercel |
| Version control | Git, GitHub |

## Application Architecture

```mermaid
flowchart TD
    A[Public and Authenticated Users] --> B[Next.js Application]
    B --> C[Authentication and Authorization]
    B --> D[Application Services]
    B --> E[Secure File Upload Services]
    C --> F[Prisma ORM]
    D --> F
    E --> F
    F --> G[(PostgreSQL)]
    E --> H[File Validation and Image Processing]
    H --> I[ImageKit Private Storage]
    J[Scheduled Cleanup] --> E
```

This diagram represents a simplified logical view of the
application architecture.

## Selected Engineering Case Studies

### 1. Secure Private File Upload Infrastructure

#### Challenge

Implement reusable file management functionality while
preventing unauthorized access to sensitive user documents
and support attachments.

#### Implementation

- Authenticated upload endpoints
- File validation and image processing
- Explicit file ownership verification
- Private storage access
- Database-backed file lifecycle management
- Controlled attachment and removal workflows
- Scheduled cleanup of expired temporary files
- Database integrity constraints

#### Outcome

A reusable file management infrastructure with automated
security and lifecycle regression tests.

### 2. Digital Petition Integrity

#### Challenge

Prevent unauthorized changes to published petition documents
and preserve the integrity of endorsement records.

#### Implementation

- SHA-256 document integrity verification
- Controlled draft and publication states
- Transactional endorsement operations
- Database-level lifecycle constraints
- Immutable published document metadata
- Immutable endorsement event history
- Guarded production publication scripts

#### Outcome

A deployed petition system with application-level and
database-level integrity controls.

### 3. Dependency Security Remediation

#### Challenge

Reduce dependency security findings while maintaining
application compatibility and production stability.

#### Implementation

- Dependency vulnerability assessment
- Compatible package upgrades
- Targeted dependency overrides
- Node.js runtime standardization
- Authentication dependency upgrades
- Automated regression testing
- Production build verification

#### Outcome

- Full dependency audit findings reduced from 43 to 16.
- All critical findings eliminated in the final release audit.
- Remaining findings assessed and documented for future work.
- Successful production deployment following remediation.

These results represent the release-time dependency audit,
not a guarantee that the application is vulnerability-free.

## Testing and Deployment Results

| Verification | Release result |
| --- | --- |
| Unit tests | 57 passed |
| Petition integration tests | 19 passed |
| TypeScript validation | Passed |
| ESLint validation | Passed |
| Production build | Passed |
| Database migrations | 21 applied |
| Production smoke tests | Passed |
| Critical dependency audit findings | 0 |

Integration testing also covered file upload security,
attachment workflows, automated cleanup, transaction
rollback and concurrency.

The complete integration suite was not rerun in one
uninterrupted execution following the final test corrections.
Affected tests were rerun successfully.

## Live Demonstration

- [Homepage](https://ournewnigeria.com)
- [Tax Calculator](https://ournewnigeria.com/tax-calculator)
- [Starlink Installer Directory](https://ournewnigeria.com/starlink-installers)
- [Digital Petition](https://ournewnigeria.com/petition)

Some application features require authentication.

## Relevant Freelance Services

The engineering work undertaken in this project is relevant
to assignments involving:

- Full-stack Next.js application development
- Secure file upload implementation
- Drag-and-drop upload components
- ImageKit integration
- Authentication and authorization
- PostgreSQL and Prisma integration
- Database integrity constraints
- Automated testing
- Dependency security remediation
- Production deployment and troubleshooting

## Intellectual Property

This repository contains public-facing project documentation.

Application source code, sensitive infrastructure details
and private user information are not included.

## Developer

**Chibuike Jideofor Igwebuike**

Independent Full-Stack Developer

- [GitHub](https://github.com/jideigwebuike)
- [LinkedIn](https://www.linkedin.com/in/chibuike-igwebuike-bb002b237)
- [Email](mailto:jideigwebuike@gmail.com)

Available for junior software engineering opportunities,
freelance development and contract assignments.

