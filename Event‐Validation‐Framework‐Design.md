
# Event Validation Framework Design - Complete

## Overview

This framework supports:

- Form-level validations
- Cross-form validations
- Event-day validations
- Event-level validations
- Database-driven rules
- Spring Expression Language (SpEL) based formulas
- Dynamic forms and modules without code changes

---

# High Level Flow

```mermaid
flowchart TD

A[User Action<br/>SAVE / SUBMIT / CONFIRM]
    --> B[Validation Service]

B --> C[Load Validation Rules from DB]

C --> D[Build Validation Context]

D --> E[Current Form Data]
D --> F[Other Forms Data]
D --> G[Multiple Form Entries]
D --> H[Event Data]

E --> I[SpEL Evaluation Engine]
F --> I
G --> I
H --> I

I --> J{Validation Passed?}

J -->|Yes| K[Continue Processing]

J -->|No| L[Collect Validation Errors]

L --> M[Return Validation Response]
```

---

# Validation Scopes

```mermaid
flowchart LR

A[FORM]
B[CROSS FORM]
C[EVENT DAY]
D[EVENT LEVEL]

A --> E[Single Form Validation]

B --> F[Multiple Forms Validation]

C --> G[All Form Entries<br/>For One Event Day]

D --> H[Entire Event Validation<br/>Across Modules]
```

---

# Database Driven Rules

## M_VALIDATION_RULE

| Column | Description |
|----------|-------------|
| RULE_CODE | Unique Rule |
| RULE_NAME | Description |
| SCOPE | FORM / CROSS_FORM / EVENT_DAY / EVENT_LEVEL |
| MODULE_ID | Module |
| FORM_ID | Form |
| ACTION_CODE | SAVE / SUBMIT / CONFIRM |
| EXPRESSION | SpEL Expression |
| ERROR_CODE | Error Code |
| ERROR_MESSAGE | User Message |
| SEVERITY | ERROR / WARNING |
| EXECUTION_ORDER | Execution Sequence |

```sql
CREATE TABLE M_VALIDATION_RULE (
    ID NUMBER PRIMARY KEY,
    RULE_CODE VARCHAR2(100),
    RULE_NAME VARCHAR2(200),
    SCOPE VARCHAR2(50),
    MODULE_ID NUMBER,
    FORM_ID NUMBER,
    ACTION_CODE VARCHAR2(50),
    EXPRESSION CLOB,
    ERROR_CODE VARCHAR2(100),
    ERROR_MESSAGE VARCHAR2(500),
    SEVERITY VARCHAR2(20),
    EXECUTION_ORDER NUMBER,
    IS_ACTIVE NUMBER(1),
    CREATED_AT DATE,
    UPDATED_AT DATE
);
```

---

# Validation Context Flow

```mermaid
flowchart TD

VC[Validation Context]

VC --> A[Current Form]

VC --> B[Other Forms]

VC --> C[Form Entries]

VC --> D[Event Data]

VC --> E[Modules]

VC --> F[Validation Functions]
```

---

# Runtime Architecture

```mermaid
flowchart TD

A[Controller/API]

A --> B[Validation Service]

B --> C[Validation Rule Cache]

B --> D[Validation Context Builder]

D --> E[Event Data Loader]

D --> F[Form Data Loader]

D --> G[Module Data Loader]

B --> H[SpEL Engine]

H --> I[Validation Functions]

H --> J[Validation Result]

J --> K[Errors]

J --> L[Success]
```

---

# Recommended Rule Execution Order

```mermaid
flowchart LR

A[Required Fields]
 --> B[Field Level Rules]
 --> C[Cross Form Rules]
 --> D[Event Day Rules]
 --> E[Event Level Rules]
```

---

# Validation Scopes Explained

## 1. Form Level Validation

Used for validating one form record.

Examples:

- Required fields
- Start time and end time
- Field format
- Field range
- Mandatory remarks

```spel
#currentForm['startTime'] != null &&
#currentForm['endTime'] != null
```

---

## 2. Cross Form Validation

Used when one form depends on another form.

Example:

- Logistics room count should match agenda room count
- Selected customer should exist in attendee form
- Agenda should exist for assigned room

```spel
#forms['logistics']['roomCount'] == #forms['agenda']['roomCount']
```

---

## 3. Event Day Validation

Used when validating multiple entries for a selected event day.

Example:

- No duplicate room assignment
- Every room should have agenda
- Room schedule should not overlap
- Presenter should not be assigned to overlapping agenda slots

```spel
!#fn.hasDuplicate(#formEntries['logistics'], 'roomId')
```

---

## 4. Event Level Validation

Used before full event submission, confirmation, or publish.

Example:

- Event should have logistics
- Event should have agenda
- Event should have attendees
- All required modules should be completed

```spel
#forms['logistics'] != null &&
#forms['agenda'] != null &&
#forms['attendees'] != null
```

---

# Java Sample Code

## Validation Scope Enum

```java
public enum ValidationScope {
    FORM,
    CROSS_FORM,
    EVENT_DAY,
    EVENT_LEVEL
}
```

---

## Validation Rule Entity

```java
@Entity
@Table(name = "M_VALIDATION_RULE")
public class ValidationRuleEntity {

    @Id
    private Long id;

    @Column(name = "RULE_CODE")
    private String ruleCode;

    @Column(name = "RULE_NAME")
    private String ruleName;

    @Column(name = "SCOPE")
    private String scope;

    @Column(name = "MODULE_ID")
    private Long moduleId;

    @Column(name = "FORM_ID")
    private Long formId;

    @Column(name = "ACTION_CODE")
    private String actionCode;

    @Lob
    @Column(name = "EXPRESSION")
    private String expression;

    @Column(name = "ERROR_CODE")
    private String errorCode;

    @Column(name = "ERROR_MESSAGE")
    private String errorMessage;

    @Column(name = "SEVERITY")
    private String severity;

    @Column(name = "EXECUTION_ORDER")
    private Integer executionOrder;

    @Column(name = "IS_ACTIVE")
    private Boolean active;
}
```

---

## Validation Request

```java
@Data
public class ValidationRequest {

    private Long eventId;
    private Long eventDayId;
    private Long moduleId;
    private Long formId;
    private Long formDataId;
    private String actionCode;
}
```

---

## Validation Context

```java
@Data
public class ValidationContext {

    private Long eventId;
    private Long eventDayId;
    private Long moduleId;
    private Long formId;
    private String actionCode;

    private Map<String, Object> currentForm;

    private Map<String, Object> forms;

    private Map<String, List<Map<String, Object>>> formEntries;

    private Map<String, Object> event;

    private Map<String, Map<String, Object>> modules;

    private ValidationFunctions fn;
}
```

---

## Validation Error

```java
@Data
@AllArgsConstructor
public class ValidationError {

    private String ruleCode;
    private String errorCode;
    private String message;
    private String severity;
}
```

---

## Validation Result

```java
@Data
public class ValidationResult {

    private boolean valid = true;

    private List<ValidationError> errors = new ArrayList<>();
}
```

---

## Validation Functions

```java
@Component("validationFunctions")
public class ValidationFunctions {

    public boolean isBefore(Object start, Object end) {

        if (start == null || end == null) {
            return false;
        }

        LocalDateTime startDate =
                LocalDateTime.parse(start.toString());

        LocalDateTime endDate =
                LocalDateTime.parse(end.toString());

        return startDate.isBefore(endDate);
    }

    public boolean hasDuplicate(
            List<Map<String, Object>> rows,
            String fieldName) {

        if (rows == null) {
            return false;
        }

        Set<Object> values = new HashSet<>();

        for (Map<String, Object> row : rows) {

            Object value = row.get(fieldName);

            if (value != null && !values.add(value)) {
                return true;
            }
        }

        return false;
    }

    public boolean allValuesExist(
            List<Map<String, Object>> source,
            String sourceField,
            List<Map<String, Object>> target,
            String targetField) {

        if (source == null || target == null) {
            return false;
        }

        Set<Object> targetValues = target.stream()
                .map(row -> row.get(targetField))
                .filter(Objects::nonNull)
                .collect(Collectors.toSet());

        return source.stream()
                .map(row -> row.get(sourceField))
                .filter(Objects::nonNull)
                .allMatch(targetValues::contains);
    }
}
```

---

## Validation Expression Service

```java
@Service
public class ValidationExpressionService {

    private final ExpressionParser parser =
            new SpelExpressionParser();

    public Boolean evaluate(
            String expression,
            ValidationContext context) {

        StandardEvaluationContext spelContext =
                new StandardEvaluationContext();

        spelContext.setVariable("currentForm", context.getCurrentForm());
        spelContext.setVariable("forms", context.getForms());
        spelContext.setVariable("formEntries", context.getFormEntries());
        spelContext.setVariable("event", context.getEvent());
        spelContext.setVariable("modules", context.getModules());
        spelContext.setVariable("fn", context.getFn());

        return parser.parseExpression(expression)
                .getValue(spelContext, Boolean.class);
    }
}
```

---

## Validation Context Builder

```java
@Component
public class ValidationContextBuilder {

    @Autowired
    private ValidationFunctions validationFunctions;

    public ValidationContext build(ValidationRequest request) {

        ValidationContext context = new ValidationContext();

        context.setEventId(request.getEventId());
        context.setEventDayId(request.getEventDayId());
        context.setModuleId(request.getModuleId());
        context.setFormId(request.getFormId());
        context.setActionCode(request.getActionCode());

        context.setCurrentForm(loadCurrentForm(request));
        context.setForms(loadForms(request));
        context.setFormEntries(loadFormEntries(request));
        context.setEvent(loadEvent(request));
        context.setModules(loadModules(request));
        context.setFn(validationFunctions);

        return context;
    }

    private Map<String, Object> loadCurrentForm(ValidationRequest request) {
        return new HashMap<>();
    }

    private Map<String, Object> loadForms(ValidationRequest request) {
        return new HashMap<>();
    }

    private Map<String, List<Map<String, Object>>> loadFormEntries(ValidationRequest request) {
        return new HashMap<>();
    }

    private Map<String, Object> loadEvent(ValidationRequest request) {
        return new HashMap<>();
    }

    private Map<String, Map<String, Object>> loadModules(ValidationRequest request) {
        return new HashMap<>();
    }
}
```

---

## Validation Service

```java
@Service
public class ValidationService {

    @Autowired
    private ValidationRuleRepository validationRuleRepository;

    @Autowired
    private ValidationContextBuilder contextBuilder;

    @Autowired
    private ValidationExpressionService expressionService;

    public ValidationResult validate(ValidationRequest request) {

        ValidationResult result = new ValidationResult();

        ValidationContext context =
                contextBuilder.build(request);

        List<ValidationRuleEntity> rules =
                validationRuleRepository.findApplicableRules(
                        request.getModuleId(),
                        request.getFormId(),
                        request.getActionCode());

        for (ValidationRuleEntity rule : rules) {

            Boolean passed =
                    expressionService.evaluate(
                            rule.getExpression(),
                            context);

            if (!Boolean.TRUE.equals(passed)) {

                result.setValid(false);

                result.getErrors().add(
                        new ValidationError(
                                rule.getRuleCode(),
                                rule.getErrorCode(),
                                rule.getErrorMessage(),
                                rule.getSeverity()));
            }
        }

        return result;
    }
}
```

---

## Validation Controller

```java
@RestController
@RequestMapping("/validations")
public class ValidationController {

    @Autowired
    private ValidationService validationService;

    @PostMapping("/execute")
    public ResponseEntity<ValidationResult> validate(
            @RequestBody ValidationRequest request) {

        ValidationResult result =
                validationService.validate(request);

        return ResponseEntity.ok(result);
    }
}
```

---

# Example API Response

```json
{
  "valid": false,
  "errors": [
    {
      "ruleCode": "ROOM_AGENDA_REQUIRED",
      "errorCode": "ROOM_AGENDA_REQUIRED",
      "message": "Agenda is required for all assigned rooms.",
      "severity": "ERROR"
    }
  ]
}
```

---

# Benefits

- Fully database-driven
- No deployment required for rule changes
- Supports dynamic event forms
- Supports single and multiple form entries
- Supports event-day validations
- Supports complete event-level validation
- Reusable validation helper functions
- Supports SAVE, SUBMIT, APPROVE, CONFIRM, PUBLISH workflows
- Rules can be cached for performance
- Easy to extend for new modules and forms

---

# Future Enhancements

- Rule versioning
- Effective from and effective to dates
- Event-type specific validations
- Rule dependency handling
- Redis/Caffeine rule cache
- Audit history for validation failures
- Parallel rule execution
- Rule test screen for admin users
