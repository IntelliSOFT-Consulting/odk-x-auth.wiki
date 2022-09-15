# Project Brief

The main objective of this project is to provide users of ODK-X-based solutions with a more user-friendly experience and minimise security risks. Through the current interface user onboarding, registration, and role creation and management are complex and tedious due to the nature of phpLDAPadmin, the web-based Lightweight Directory Access Protocol (LDAP) administration tool used.

Secondly, it is impossible to support some workflows that are needed in production environments. When utilizing ODK-X, it is currently not possible to;
1. Securely generate and hand over credentials to end-users (via email, SMS, or any communication channel).
> * Technical system administrators have to create these accounts, note down the credentials and send them to the application users. This approach works well only for environments with a small IT staff, or in cases where a small number of ad-hoc accounts are needed.
2. Handle any password resetting or do minimal account-related functionality without an IT support’s intervention.

Our solution is to design and develop a web user interface (UI) through which user accounts, groups, and their respective roles will be managed (created, read, modified and deleted) to make the process of onboarding new users and providing support faster. The custom web user interface will communicate with OpenLDAP through a custom API.

Additionally, this application will be used to activate user accounts and initiate password reset requests. Users will receive email notifications once any action related to their account is taken. During password reset requests, users will be redirected to this UI to change their passwords.
