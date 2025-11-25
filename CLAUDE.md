# CLAUDE.md - AI Assistant Guide for teste_

## Project Overview

This repository contains **n8n workflow node configurations** for medical appointment scheduling integration with the DigitalClinAPI. It serves as a configuration storage and version control for n8n automation nodes.

## Repository Structure

```
teste_/
├── CLAUDE.md              # This file - AI assistant guidance
├── node_corrigido.json    # Main n8n node configuration for appointment creation
└── .git/                  # Git version control
```

## Main Components

### node_corrigido.json

An **n8n HTTP Request Tool node** configuration that:
- Creates medical appointments via POST to `https://api.digitalclinapi.com.br/api/appointments`
- Uses AI-driven parameter extraction (`$fromAI` function) for dynamic data
- Includes input validation ensuring all IDs are positive integers
- Contains helper functions for CPF and phone number sanitization

**Key Features:**
- **Tenant ID**: 14009
- **Node Type**: `n8n-nodes-base.httpRequestTool` (v4.2)
- **Purpose**: AI Tool for appointment scheduling automation

## Technical Details

### n8n Expression Syntax

The `jsonBody` field uses n8n's expression syntax:
- `={{ ... }}` - Expression wrapper
- `$fromAI('param_name', 'description', 'type')` - AI parameter extraction
- IIFE pattern `(() => { ... })()` for complex logic

### Data Validation Functions

```javascript
// Ensures numeric values are positive, falls back to default
ensurePositive(value, fallback)

// Removes non-digit characters from CPF
cleanCPF(cpf)

// Removes non-digit characters from phone numbers
cleanPhone(phone)
```

### API Fields

| Field | Type | Description |
|-------|------|-------------|
| `id_agenda` | number | Schedule ID (required) |
| `patient_name` | string | Patient full name |
| `cpf` | string | Brazilian tax ID (digits only) |
| `email` | string | Patient email |
| `phone_cell` | string | Cell phone (digits only) |
| `client_id` | number | Client ID |
| `id_user` | number | Doctor/User ID |
| `specialty_id` | number | Medical specialty ID |
| `procedure_id` | number | Procedure type ID |
| `insurance_id` | number | Health insurance ID |

## Development Conventions

### Commit Message Format

Use Portuguese commit messages with prefixes:
- `Fix:` - Bug fixes (e.g., `Fix: Corrige node n8n removendo JSON.stringify do jsonBody`)
- `Feat:` - New features
- `Refactor:` - Code refactoring
- `Docs:` - Documentation updates

### JSON Formatting

- Use 2-space indentation
- Keep jsonBody expressions on single logical lines (within the JSON string)
- Maintain readable IIFE pattern for complex expressions

### n8n Node Configuration Rules

1. **Never use `JSON.stringify`** on jsonBody - n8n handles serialization automatically
2. **Always validate IDs** - Ensure positive integers with fallback values
3. **Sanitize user input** - Clean CPF and phone numbers of non-digit characters
4. **Use descriptive node names** - Snake_case format (e.g., `cria_agendamento`)

## Working with This Repository

### Making Changes

1. Read `node_corrigido.json` before making modifications
2. Validate JSON syntax after changes
3. Test expressions in n8n editor before committing
4. Document any new parameters or validation logic

### Common Tasks

**Update API endpoint:**
- Modify the `url` field in the parameters section

**Add new fields:**
- Add to the `appointment` object in the jsonBody expression
- Include `$fromAI()` call with proper type and description
- Add validation using `ensurePositive()` for numeric fields

**Change default values:**
- Update fallback values in `ensurePositive()` calls
- Update string defaults in `||` expressions

## Security Notes

- API credentials (X-Signature) are stored in the configuration
- Tenant ID identifies the organization context
- CPF data handling should comply with LGPD (Brazilian data protection law)

## Integration Context

This node is designed to work as part of an **AI Agent workflow** in n8n:
- Connected as an AI Tool (`ai_tool` connection type)
- Parameters extracted dynamically from AI conversation context
- Suitable for chatbot or virtual assistant integrations

## Troubleshooting

### Common Issues

1. **JSON.stringify errors**: The jsonBody must return a plain object, not a string
2. **Invalid ID errors**: Check that ensurePositive fallbacks are set correctly
3. **API authentication failures**: Verify X-Tenant-ID and X-Signature headers

### Validation Checklist

- [ ] JSON syntax is valid
- [ ] All required fields have fallback values
- [ ] IDs are validated as positive integers
- [ ] Phone/CPF sanitization is applied
- [ ] Expression syntax is correct (`={{ }}` wrapper)
