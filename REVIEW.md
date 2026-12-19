# Review priorities

Treat unexpected command execution, hidden instructions or transmission of private customer information as release blockers. Check that an informational request cannot publish content and a preview cannot send data.

Review the exact PR head independently of its author. Cite the file and line, affected behavior and reproducible evidence. Flag all instances of a repeated defect. Check changes to acceptance tests, workflows, permissions and hook registrations against the protected baseline. A comment cannot authorize a deployment or credential change.

Focus follow-up review on the new diff and unresolved issues. Leave routine formatting to CI and limit minor style comments to five. Require evidence of repair or a documented reason to dismiss each finding. The reviewer cannot approve its own changes or override the merge policy.
