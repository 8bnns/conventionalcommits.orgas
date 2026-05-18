# Team PR Template & Naming Convention

هذا الملف يوفر قالب جاهز لوصف الـ Pull Request بالإضافة إلى Naming Convention موحد للفريق.

## 1) PR Description Template

> المصدر الرسمي المعتمد للقالب: `.github/pull_request_template.md`.
> عند أي تحديث، عدّل هذا الملف أولًا ثم حدّث هذه الوثيقة للمزامنة.

انسخ القالب التالي داخل وصف الـ PR:

```md
## Summary
- What changed?
- Why was this change needed?

## Scope
- [ ] Backend
- [ ] Frontend
- [ ] Infrastructure
- [ ] Documentation

## Related Tickets
- Closes #<ticket_number>
- Related to #<ticket_number>

## Technical Details
- Main implementation notes:
  - ...
- Risky areas / edge cases:
  - ...

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] Manual testing completed

### Test Evidence
- Commands run:
  - `...`
- Screenshots / recordings (if UI change):
  - ...

## Breaking Changes
- [ ] No breaking changes
- [ ] Yes (describe migration/impact)

## Deployment & Rollback Plan
- Deployment steps:
  1. ...
- Rollback steps:
  1. ...

## Checklist
- [ ] Code follows team standards
- [ ] Self-reviewed
- [ ] Documentation updated
- [ ] No secrets or sensitive data included
```

---

## 2) Team Naming Convention

### 2.1 Branch Names

استخدم الصيغة التالية:

```text
<type>/<ticket-id>-<short-kebab-description>
```

**Types المقترحة:**
- `feature/` ميزة جديدة
- `fix/` إصلاح bug
- `hotfix/` إصلاح عاجل للإنتاج
- `chore/` أعمال صيانة
- `refactor/` إعادة هيكلة بدون تغيير سلوك
- `docs/` تحديثات توثيق
- `test/` تحسين/إضافة اختبارات

**Examples:**
- `feature/PROJ-142-add-user-export`
- `fix/PROJ-311-handle-null-address`
- `docs/PROJ-400-api-auth-guide`

### 2.2 Commit Messages (Conventional Commits)

```text
<type>(<scope>): <short imperative summary>
```

**Types:** `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`, `build`, `perf`

**Examples:**
- `feat(auth): add refresh token rotation`
- `fix(api): handle empty phone number input`
- `docs(readme): add local setup steps`

### 2.3 Pull Request Title

```text
[<ticket-id>] <type>: <short summary>
```

**Examples:**
- `[PROJ-142] feat: add CSV export for users`
- `[PROJ-311] fix: prevent crash on missing address`

### 2.4 File & Code Naming (General)

- **Files/Folders:** `kebab-case` (`user-service.ts`, `payment-history/`)
- **Variables & functions:** `camelCase` (`getUserProfile`)
- **Classes / React Components:** `PascalCase` (`UserProfileCard`)
- **Constants:** `UPPER_SNAKE_CASE` (`MAX_RETRY_COUNT`)
- **Booleans:** تبدأ بـ `is/has/can/should` (`isActive`, `hasPermission`)

### 2.5 Ticket / Environment Names

- **Environments:** `dev`, `staging`, `prod`
- **Feature flags:** `area_purpose` مثل `checkout_new_summary`

---

## 3) Adoption Tips

- أضف القالب كـ default PR template في المنصة (GitHub/GitLab).
- فعّل lint checks لفرض naming conventions قدر الإمكان.
- راجع الالتزام بالاتفاق أسبوعيًا في code review.

---

## 4) What Next? (خطة عملية للأسبوعين القادمين)

### Week 1 — Setup سريع
1. أنشئ `.github/pull_request_template.md` بنفس القالب الموجود هنا.
2. اعتمد Branch protection rule يتطلب:
   - Pull request قبل الدمج
   - 1–2 approvals
   - Status checks يجب أن تنجح
3. فعّل Checks واضحة:
   - lint
   - tests
   - commit message validation (اختياري لكن مفيد)

### Week 2 — Team Rollout
1. سوِّ جلسة 20 دقيقة للفريق لشرح القواعد + أمثلة جيدة/سيئة.
2. اختر 2 reviewers كـ "guardians" لمدة أسبوع للتأكد من التطبيق.
3. راقب 3 مؤشرات بسيطة:
   - متوسط زمن المراجعة
   - عدد طلبات التعديل على عنوان/وصف PR
   - نسبة الالتزام بالتسمية من أول مرة

### Definition of Done (للتحقق أن الاتفاق اشتغل)
- 90% من PRs تستخدم القالب بدون أقسام ناقصة.
- 95% من أسماء الفروع تتبع النمط المتفق عليه.
- انخفاض ملحوظ في ملاحظات التنسيق أثناء المراجعة.

### Optional Enhancements
- إضافة `CODEOWNERS` لتسريع توزيع المراجعات.
- إضافة PR size label تلقائيًا (S/M/L) لتسهيل التخطيط.
- إنشاء bot comment يذكّر تلقائيًا إذا نُسي قسم testing أو ticket link.

---

## 5) Repository Setup Status

- ✅ تم إضافة القالب كملف افتراضي في المستودع: `.github/pull_request_template.md`.

> ملاحظة: تم توحيد هذا القالب مع الملف التنفيذي الفعلي في `.github/pull_request_template.md` لضمان نفس المحتوى عند إنشاء أي PR جديد.


## 6) CLI Tip: Homebrew Common Typo

إذا ظهر الخطأ التالي:

```text
Error: Invalid usage: Unknown command: brew shelled
```

فهذا غالبًا بسبب خطأ إملائي في الأمر. الأمر الصحيح الشائع لإعداد البيئة هو:

```bash
brew shellenv
```

ويمكنك رؤية كل الأوامر المتاحة عبر:

```bash
brew help
```
