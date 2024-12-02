# Welcome to the Cyber-Prepa-Back wiki

# Important details about the API

1. The student and users ids must be in lowercase ex. `a01656583` | `l01656573` the actual regex is `r"^[a|l][0-9]{8}$"`
2. Users may not have a _@tec.mx_ email.
3. The password recovery email doesn't work on _@tec.mx_ emails since the provider seems to block the emails sended by an app. So it's currently disabled.
    - Maybe a verified SMTP provider is required for it to work.

# Index

1. [Structure of the project](Structure.md)
2. [Development Setup](Development-Setup.md)
3. [Database Changes](Database-Changes.md)
4. [Tests Guide](Tests-Guide.md)
5. [Tests Cases description](Test-Cases.md)
6. [How to Contribute](Contribute.md)
7. [Deployment Guide](Deployment.md)
