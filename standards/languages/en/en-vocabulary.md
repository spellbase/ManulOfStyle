# Modular Authoring Norms for Users and LLMs. Requirements for Technical Text in English. Vocabulary

## Abort

| ID          | Requirement                                                                     |
|-------------|---------------------------------------------------------------------------------|
| R.ENVO.1010 | End-user documentation must use *cancel* for cancellation of an operation.      |
| R.ENVO.1020 | End-user documentation must use *end* for ending a communication or connection. |
| R.ENVO.1030 | End-user documentation must use *quit* for closing a program.                   |
| R.ENVO.1040 | End-user documentation must use *stop* for stopping a hardware operation.       |
| R.ENVO.1050 | Technical documentation must not use the word *abort* in running text.          |
| R.ENVO.1060 | Technical documentation must reproduce *abort* verbatim in an API name.         |
| R.ENVO.1070 | Technical documentation must reproduce *abort* verbatim in a product name.      |
| R.ENVO.1080 | The word *abort* must not be used in end-user documentation.                    |

| ID          | Example                         |
|-------------|---------------------------------|
| E.ENVO.1090 | Replacing *abort* in user prose |

The following sentence violates R.ENVO.1080:

*If the printer stops responding, abort the print job from the queue.*

The sentence may be corrected as follows:

*If the printer stops responding, cancel the print job from the queue.*

## Click

| ID          | Requirement                                                                     |
|-------------|---------------------------------------------------------------------------------|
| R.ENVO.1310 | *click* must be used to describe a user's choosing a command in a graphical UI. |
| R.ENVO.1320 | *click* must be used to describe a user's choosing an option in a graphical UI. |
| R.ENVO.1330 | The phrase *click at* must not be used.                                         |
| R.ENVO.1340 | The phrase *click on* must not be used.                                         |

| ID          | Example                                 |
|-------------|-----------------------------------------|
| E.ENVO.1350 | Avoiding *click on* in a procedure step |

The following sentence violates R.ENVO.1340:

*Click on **OK** to save the file.*

The sentence may be corrected as follows:

*Click **OK** to save the file.*

## General Word Choice

| ID          | Requirement                                                                 |
|-------------|-----------------------------------------------------------------------------|
| R.ENVO.0010 | A word listed as deprecated in this standard must not be used.              |
| R.ENVO.0020 | An API name that contains a deprecated word must be reproduced verbatim.    |
| R.ENVO.0030 | A product name that contains a deprecated word must be reproduced verbatim. |
| R.ENVO.0040 | The word *need* must not express an optional choice.                        |
| R.ENVO.0050 | The word *utilize* must not be used.                                        |
| R.ENVO.0060 | The word *want* must not express an obligation.                             |

| ID          | Example                           |
|-------------|-----------------------------------|
| E.ENVO.0070 | Distinguishing *need* from *want* |

The following sentence violates R.ENVO.0060:

*If you want a laser printer driver, you need to install one.*

The sentence may be corrected as follows:

*If you want to use a laser printer, you need a laser printer driver.*

## Upgrade

| ID          | Requirement                                                           |
|-------------|-----------------------------------------------------------------------|
| R.ENVO.1410 | *upgrade* must be used to refer to moving to a newer product version. |
| R.ENVO.1420 | The word *update* must not express a product version upgrade.         |

| ID          | Example                               |
|-------------|---------------------------------------|
| E.ENVO.1430 | Using *upgrade* for a product version |

*This guide explains how to upgrade from version 3.0 to version 4.0.*

## Utilize

| ID          | Requirement                                                                       |
|-------------|-----------------------------------------------------------------------------------|
| R.ENVO.1110 | *use* must be used instead of *utilize*.                                          |
| R.ENVO.1120 | If *use* is insufficiently specific, a more specific verb must replace *utilize*. |

| ID          | Example             |
|-------------|---------------------|
| E.ENVO.1130 | Replacing *utilize* |

The following sentence violates R.ENVO.0050:

*The module utilizes expanded memory when it is available.*

The sentence may be corrected as follows:

*The module uses expanded memory when it is available.*

## Who and That

| ID          | Requirement                                              |
|-------------|----------------------------------------------------------|
| R.ENVO.1210 | *that* must not be used in clauses that refer to people. |
| R.ENVO.1220 | *that* must not be used in clauses that refer to users.  |
| R.ENVO.1230 | *who* must be used in clauses that refer to people.      |
| R.ENVO.1240 | *who* must be used in clauses that refer to users.       |

| ID          | Example               |
|-------------|-----------------------|
| E.ENVO.1250 | Using *who* for users |

The following sentence violates R.ENVO.1220:

*Custom Setup is for experienced users that want to change the default configuration.*

The sentence may be corrected as follows:

*Custom Setup is for experienced users who want to change the default configuration.*