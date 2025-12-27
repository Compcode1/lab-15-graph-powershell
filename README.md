LAB 15 — MICROSOFT GRAPH POWERSHELL: IDENTITY OBJECTS, PERMISSIONS, AND CONSENT

PURPOSE OF THIS LAB
This lab establishes the exact identity-object and permission mechanics that appear in SC-300 exam questions that use Microsoft Graph PowerShell (New-, Get-, Update- style commands).

This lab is NOT about app interaction.
This lab IS about understanding:
• Which object exists where
• Which command modifies which object
• Which ID must be used in which command
• Where permissions are requested vs granted vs enforced

Nothing else happens until these mechanics are understood.

────────────────────────────────────────
PHASE 1 — AUTHENTICATION CONTEXT
────────────────────────────────────────

You authenticated to Microsoft Graph using delegated admin permissions.

Command (conceptual):
Connect-MgGraph -Scopes Application.ReadWrite.All, Directory.ReadWrite.All

Meaning:
• You authenticated as a human administrator
• Microsoft Entra ID issued delegated tokens ABOUT YOU
• Microsoft Graph PowerShell can now modify directory objects on your behalf

No applications exist yet.
No permissions exist yet.
Only admin context is established.

────────────────────────────────────────
PHASE 2 — APPLICATION OBJECT (APP REGISTRATION)
────────────────────────────────────────

You created an application object.

Command:
New-MgApplication -DisplayName "Lab15-Graph-App"

What this creates:
• A global application definition
• This object lives at the directory (tenant) level
• It does NOT sign in
• It does NOT run
• It does NOT access anything

This object defines WHAT THE APP COULD ASK FOR.

IDs created here:
• Application (Client) ID
  - Public OAuth identifier
  - Used by clients during token requests
• Application Object ID
  - Internal directory object ID
  - Used when MODIFYING the application configuration

Important exam rule:
If a command changes requested permissions, redirect URIs, or app configuration,
you must use the APPLICATION OBJECT ID.

────────────────────────────────────────
PHASE 3 — SERVICE PRINCIPAL (ENTERPRISE APPLICATION)
────────────────────────────────────────

You created a service principal.

Command:
New-MgServicePrincipal -AppId <Application (Client) ID>

What this creates:
• A tenant-local instance of the application
• This is the identity that actually participates in sign-ins
• This is what Conditional Access, assignments, and consent apply to

Important distinction:
Application Object = blueprint
Service Principal = deployed identity in THIS tenant

ID created here:
• Service Principal Object ID
  - Used when granting permissions or assigning users

Exam rule:
If a command grants access or consent, you must target the SERVICE PRINCIPAL.

────────────────────────────────────────
PHASE 4 — PERMISSION DEFINITIONS (RESOURCE-OWNED)
────────────────────────────────────────

Microsoft Graph already defines permissions such as:
• User.Read
• Directory.Read.All
• Mail.Read

These permissions:
• Live on the RESOURCE (Microsoft Graph)
• Are immutable to you
• Exist whether or not your tenant uses them

You did NOT create User.Read.
You referenced it.

This is why we say:
“Permission definitions live on the resource.”

────────────────────────────────────────
PHASE 5 — PERMISSION REQUEST (APPLICATION OBJECT)
────────────────────────────────────────

You configured the application to REQUEST a delegated permission.

Command (conceptual):
Update-MgApplication -ApplicationId <Application Object ID> -RequiredResourceAccess ...

What this does:
• Adds a permission REQUEST to the application object
• States: “If this app is ever used, it wants User.Read from Microsoft Graph”
• Does NOT grant access
• Does NOT create consent

Exam rule:
Permission REQUESTS are always configured on the APPLICATION OBJECT.

────────────────────────────────────────
PHASE 6 — PERMISSION GRANT / CONSENT (SERVICE PRINCIPAL)
────────────────────────────────────────

You granted admin consent.

Result:
• ConsentType = AllPrincipals
• Scope = User.Read
• Resource = Microsoft Graph
• Client = Service Principal

What this means:
• Microsoft Graph now trusts this service principal
• Any signed-in user can satisfy User.Read through this app
• This is ADMIN CONSENT, not user consent

Exam rule:
Consent is always stored as a relationship between:
SERVICE PRINCIPAL ↔ RESOURCE SERVICE PRINCIPAL

────────────────────────────────────────
PHASE 7 — USER ASSIGNMENT (NOT REQUIRED HERE)
────────────────────────────────────────

AssignmentRequired = false

Meaning:
• Users do not need to be explicitly assigned
• If a user signs in through this app, consent already exists

If AssignmentRequired were true:
• You would need to assign users to the service principal

────────────────────────────────────────
WHAT THIS LAB PROVED
────────────────────────────────────────

You now understand and executed:

• Application object creation
• Service principal creation
• Permission definition vs permission request vs permission grant
• Delegated permission flow
• Admin consent mechanics
• Which ID is used where and why

No app code is required.
No sign-in is required.
This lab exists to support multi-line exam questions.

────────────────────────────────────────
EXAM MENTAL MODEL (CRITICAL)
────────────────────────────────────────

When reading SC-300 command-chain questions, ask:

1. Is the command MODIFYING what the app asks for?
   → Application Object ID

2. Is the command GRANTING access or consent?
   → Service Principal Object ID

3. Is the permission name like User.Read?
   → It belongs to the RESOURCE, not your tenant

4. Is the question about “cannot access Graph”?
   → Missing REQUEST (application object) or missing CONSENT (service principal)

────────────────────────────────────────
END OF LAB
────────────────────────────────────────
