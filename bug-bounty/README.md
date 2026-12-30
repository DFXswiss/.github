# Bug bounty program text

[compass-program.md](compass-program.md) is the source of truth for the DFX.swiss program text that
Compass Security publishes on its bug bounty platform. Compass mirrors this file; DFX.swiss does not
edit the text anywhere else.

## Workflow

1. Change `compass-program.md` through a pull request in this repository.
2. After the merge, ask Compass Security to publish the new version of the file.
3. Verify that the published text matches the file: the field `description` of the program with
   `"id": 14` in `GET https://bugbounty.hacking-lab.com/api/pub/v1/programs` must equal the file
   (apart from the trailing newline), for example from the repository root:

```bash
curl -s https://bugbounty.hacking-lab.com/api/pub/v1/programs \
  | jq -r '.[] | select(.id == 14) | .description' \
  | diff - bug-bounty/compass-program.md && echo "published text matches"
```

The program text carries the three central statements of the program in the same wording as
[SECURITY.md](../SECURITY.md) and links to that file for everything else: the details of scope, risk
levels and rewards, exclusions, program-specific rules and intended behavior. Change those details in
SECURITY.md, not here. Keep the three statements identical in both files: a change to one of them
changes both files in the same pull request.
