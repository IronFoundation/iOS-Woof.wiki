## Meet the team

| Name |  Github Contact | Role | Availble hours (GMT+3) |
|---|---|---| --- |
| Nadzeya Shpakouskaya | [@NadzeyaShpakouskaya](https://github.com/NadzeyaShpakouskaya) | PO, SWE | Monday-Friday, 9.00 - 15.00 | 
| Alex Zavadski | [@iBYarchitect](https://github.com/iBYarchitect) | PM, SWE | Monday-Friday, 9.00 - 15.00 |
| Julya Kmita | [@julyakmita](https://github.com/julyakmita) | SWE | Monday-Friday, 3.00 - 13.00
| Ivan | [@kirpichonok](https://github.com/kirpichonok) | SWE | Mon - Thur, 09:00 - 15:00<br />Fri, 08:00 - 14:00 |
| Yuliya Nastiushkina | [@YuliaNastiushkina](https://github.com/YuliaNastiushkina) | PO, SWE | Monday-Friday, 9.00 - 14.30 |
| Marina Tihonovich | [@marinkman](https://github.com/marinkman) | TL, SWE | Monday-Friday, 10.00 - 16.00 |
| Alexander Levitski | [@levvaa](https://github.com/levvaa) | SWE | Monday-Friday, ????????????? |

## Team rules

1. Politeness
*  Keep the work process positive: be friendly and cheerful. Be polite and responsive.
*  Respect each other: do not use excessive or inappropriate language.
*  Try to avoid discussing political, religious or other offensive topics.
*  Do not send harmful links or materials. Examples are spam, malicious code, etc.
*  Resolve conflicts in person. If the conflict does not work out on its own, contact the TL.

2. IM
* Use appropriate channels to post content in Slack.
* Do not create private channels, all the information should be shareable.
* Use threads to avoid channel pollution.
* It’s recommended to use emoji reactions to show your reaction.
* Try to write direct and laconic messages. That helps to quickly understand the meaning of written.
* Distinguish personal and work topics.

3. Group calls
* Use “small talks” to break the ice.
* Mute the microphone if you are not a speaker at the moment.
* Warn the group if you’re unavailable (post AFK message) or have to leave.
* Don't interrupt. Put your hand up if you have some questions or notice.
* Respect each other's time, and avoid long discussions of specific issues.

4. Time
* Time is an expensive resource!
* Don’t be late for a meeting. Communicate in advance. Warn if you’re late.
* Respond to event invitations in the calendar explicitly.

5. Help

* If you seek help, formulate your request as clearly/detailed as possible. Describe what you have tried, what is expected and actual behavior. If necessary, attach a code snippet or screenshot.
* Don't be afraid to ask a question if you are stuck.
* If you are stuck on a task, write in `Slack` and initiate a call to avoid blocking the team.
* Use constructive criticism: if you don't like something, then don’t just say “that it’s bad”, but please also suggest improvements.

5. GitHub
* Every commit in the main/master branch must be compilable and ready-to-build;
* Commit messages must be clear and correct;
* All branches should be created from the main branch, if there is no additional note in the issue;
* The name of a new branch should show the issue type(feature, bug fix), issue number, and branch name and follow this pattern [type_of_task - #issue_from_backlog - title]. For example: **feature-1-create-project.**
* Merge restrictions to the main branch:
   - minimum two approvals;
   - all conversations should be closed (resolved) after exhaustive discussion.

6. Code formatting
* Use Swiftlint and Swiftformat to format the code that you provide for review. The configuration files with our team rules for these tools are already in the root directory of the project.
* You can turn off the Swiftlint's `force_unwrapping` rule for some files in the test target to avoid usage of ugly `try XCTUnwrap` syntax and auxiliary constructs such as `if let`, `guard let` to get unwrapped value. To do that you can use comment `// swiftlint:disable force_unwrapping`. For more information see [the link](https://github.com/realm/SwiftLint#disable-rules-in-code).

