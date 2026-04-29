---
type: Note
related_to: "[[ncbs-admin-user-management]]"
status: Active
---
# NCBS Admin User Management

## Overview

Admin and Learner User Management functionality for the NCBS system, including user creation, listing, and registration workflows.

### NCBS-172 - Learner Management User Creation

**URL**: <https://skilllane.atlassian.net/browse/NCBS-172>

Implement learner user creation and invitation flow in the Learner Management menu.

- **New**: Confirmation popup before user creation

![image.png](attachments/1777350257250-image.png)

- **New**: User creation page

![image.png](attachments/1777350234600-image.png)

### NCBS-170 - Admin Management User Creation

**URL**: <https://skilllane.atlassian.net/browse/NCBS-170>

Implement admin user creation and invitation flow in the Admin Management menu.

- **New**: User creation page at `/learner/create`
- **New**: Confirmation popup before user creation

![image.png](attachments/1777350234600-image.png)![image.png](attachments/1777350257250-image.png)

### NCBS-111 - Central Administrator Registration

**URL**: <https://skilllane.atlassian.net/browse/NCBS-111>

Central Administrator registration with validation and error handling.

- **Bug Fix**: Validate invitation link expiration
- **Bug Fix**: Match invitation citizenId with ThaiD user citizenId
- **New**: Resend button with API integration *** discus

![image.png](attachments/1777350956684-image.png)![image.png](attachments/1777349587233-image.png)

**Validation Rules**:

- Invitation links must not be expired
- Thai ID from invitation must match ThaiD authenticated user

### NCBS-171 - Learner User List

**URL**: <https://skilllane.atlassian.net/browse/NCBS-171>

Display learner users in a data table within the Learner Management menu.

- **New**: Tab labeled "จัดการผู้เรียน" (Manage Learners)
- **New**: Role column (บทบาท)
- **New**: Authentication Status column (ยืนยันตัวตน)
- **Updated**: Account Status column wording (สถานะบัญชี)
- **Polish**: UI improvements

![image.png](attachments/1777350681259-image.png)

### NCBS-169 - Admin User List

**URL**: <https://skilllane.atlassian.net/browse/NCBS-169>

Display admin users in a data table within the Admin Management menu.

- **Update**: Tab labeled "จัดการผู้ใช้งาน" → "จัดการผู้ดูแลระบบ" (Manage Administrators)
- **New**: Role column (บทบาท)
- **New**: Authentication Status column (ยืนยันตัวตน)
- **Updated**: Account Status column wording (สถานะบัญชี)
- **Polish**: UI improvements

![image.png](attachments/1777350772389-image.png)

### NCBS-113 - Learner Registration

**URL**: <https://skilllane.atlassian.net/browse/NCBS-113>

Learner registration with validation and error handling.

- **Bug Fix**: Duplicate email validation
- **Bug Fix**: Verify email page expiration check
- **Bug Fix**: Error fallback handling after ThaiD authentication

## UI Components

- User data tables with Role, Authentication Status, and Account Status columns
- User creation forms with confirmation dialogs
- Resend invitation button
- Thai tabs for "จัดการผู้เรียน" and "จัดการผู้ดูแลระบบ"
