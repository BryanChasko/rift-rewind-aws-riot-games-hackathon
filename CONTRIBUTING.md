# contributing to rift-rewind-aws-riot-games-hackathon

this file is for every contributor, human or agent. agents follow it without asking: the rules below already answer
the questions about branches, commits, pushes, pull requests and landing. a change is not done until it is merged
or the blocked report (see "blocked report" below) is written

## the loop

1. restate the goal and the check that proves it in two lines
2. branch in this checkout: `git switch -c agent/<yyyymmdd>-<slug>` (people may use any prefix). a separate
   worktree only when this checkout holds uncommitted work you did not make, placed next to this checkout as
   `../rift-rewind-aws-riot-games-hackathon-wt-<branch>`
3. make the smallest change that passes the check
4. run the checks the task names and any check the commands section below lists. a failed hook or check means fix and run again
5. commit, one commit per unit of work, conventional prefix (`feat`, `fix`, `docs`, `chore`, `test`, `refactor`),
   body says why
6. push and open the pull request in the same session: `git push -u origin <branch>`, then `gh pr create`. the
   body lists what changed, how it was verified (command and exit code) and what was not done
7. review: a reviewer other than the writer reads the diff and runs the check. a failed review gets one correction
   pass
8. land it: once the review passes and the checks are green, merge the pull request, delete the branch and pull the
   default branch. when this repo's README or AGENTS.md requires a human approval first, do not merge until that
   approval is given: request it in the pull request and record the open approval in `STATUS.md`. a merge is undone
   with a revert pull request, never with a force push
9. update `STATUS.md` (create it if missing): what landed, what is live, what is owed

## rules that stop half-finished work

| rule                                | detail                                                                                                                                                                                                  |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| no temp directories                 | never `/tmp`, `~/tmp`, `mktemp` or `tempfile` for work. scratch goes in `.scratch/` in this checkout (gitignored), evidence that should be kept goes in the repo. work in a temp directory is lost work |
| push the same session               | a commit that is not pushed does not exist for anyone else. never end a session with local-only commits                                                                                                 |
| a pushed branch gets a pull request | open it in the same session, even when the work is partial: mark it draft and say what is missing                                                                                                       |
| land what passes                    | a reviewed, passing pull request is merged in the same session, unless step 8 holds it for a required approval                                                                                          |
| never skip the hooks                | no `--no-verify`. a hook failure is a bug to fix, in the change or in the hook                                                                                                                          |
| no destructive git                  | no force push, history rewrite, `reset --hard`, `clean -f` or `branch -D`. take the non-destructive path                                                                                                |
| clean up what you replaced          | delete branches, files, images and cloud resources you created and replaced, the same session, and list them in `STATUS.md`                                                                             |
| leave other work alone              | uncommitted changes or branches you did not make are not yours to edit, move or delete                                                                                                                  |
| done needs evidence                 | a claim of done names the command and its exit code, or the file and line. an unchecked claim is not done                                                                                               |
| blocked, not stopped                | when a step fails twice the same way, change the approach. on the third failure write the blocked report (below). that report is the only acceptable way to stop short                                  |
| secrets stay out                    | no keys, tokens or passwords in files, commits, logs or command lines. keep secrets in the secret store the task names; the commands section names it only if a repo file does                          |

## blocked report

when a step has failed three times, stop that step and write the report in two places: the pull request (open it as
a draft if it is not open yet) and a `blocked` row in `STATUS.md`. the report has four lines:

- step: what you were doing
- command: the one failing command, exactly as run
- output: its last lines and exit code
- tried: the approaches that failed, one line each

then push. the next person or agent starts from that report

## commands for this repo

- ci check (.woodpecker/cdk-deploy.yml): `yum install -y -q nodejs npm >/dev/null 2>&1` (.woodpecker/cdk-deploy.yml:50)
- ci check (.woodpecker/cdk-deploy.yml): `cat > /root/.aws/config <<EOF` (.woodpecker/cdk-deploy.yml:53)
- ci check (.woodpecker/cdk-deploy.yml): `[profile ci-deploy]` (.woodpecker/cdk-deploy.yml:54)
- ci check (.woodpecker/cdk-deploy.yml): `region = us-east-2` (.woodpecker/cdk-deploy.yml:55)
- ci check (.woodpecker/cdk-deploy.yml): `EOF` (.woodpecker/cdk-deploy.yml:53)
- ci check (.woodpecker/cdk-deploy.yml): `aws sts get-caller-identity` (.woodpecker/cdk-deploy.yml:58)
- ci check (.woodpecker/cdk-deploy.yml): `npx cdk deploy --require-approval never --outputs-file outputs.json` (.woodpecker/cdk-deploy.yml:60)
- ci check (.woodpecker/frontend-deploy.yml): `cat > /root/.aws/config <<EOF` (.woodpecker/frontend-deploy.yml:53)
- ci check (.woodpecker/frontend-deploy.yml): `[profile ci-deploy]` (.woodpecker/frontend-deploy.yml:54)
- ci check (.woodpecker/frontend-deploy.yml): `region = us-west-2` (.woodpecker/frontend-deploy.yml:55)
- ci check (.woodpecker/frontend-deploy.yml): `EOF` (.woodpecker/frontend-deploy.yml:53)
- ci check (.woodpecker/frontend-deploy.yml): `aws sts get-caller-identity` (.woodpecker/frontend-deploy.yml:58)
- ci check (.woodpecker/frontend-deploy.yml): `aws cloudfront create-invalidation --distribution-id ECC3LP1BL2CZS --paths "/learning/api/*"` (.woodpecker/frontend-deploy.yml:60)
- ci check (.woodpecker/security.yml): `gitleaks detect --verbose --source . --exit-code 1` (.woodpecker/security.yml:9)
- documented in the README, run it when the task needs it: `git clone https://github.com/BryanChasko/rift-rewind-aws-riot-games-hackathon.git` (README.md:139)
- in `riot-api-cdk/`, setup or build, documented in the README: `npm install` (README.md:143)
- setup or build, documented in the README: `yarn install` (README.md:146)
- in `riot-api-cdk/`, setup or build, documented in the README: `npx cdk bootstrap` (README.md:153)
- in `riot-api-cdk/`, deploy step in the README, run it only when the task says deploy: `npx cdk deploy --profile your-aws-profile` (README.md:154)
- in `rift-rewind-hackathon-aws/`, setup or build, documented in the README: `yarn build` (README.md:174)
- in `rift-rewind-hackathon-aws/`, deploy step in the README, run it only when the task says deploy: `aws s3 sync dist/ s3://your-bucket/path/ --profile your-aws-profile` (README.md:175)
- setup or build, documented in the README: `yarn build` (README.md:207)
- deploy step in the README, run it only when the task says deploy: `aws s3 sync dist/ s3://your-bucket-name/path/ --profile your-aws-profile` (README.md:210)
- in `rift-rewind-hackathon-aws/`, format: `yarn run format` (rift-rewind-hackathon-aws/package.json:11)
- in `rift-rewind-hackathon-aws/`, lint: `yarn run lint` (rift-rewind-hackathon-aws/package.json:9)
- in `rift-rewind-hackathon-aws/`, type-check: `yarn run type-check` (rift-rewind-hackathon-aws/package.json:13)
- in `rift-rewind-hackathon-aws/`, build: `yarn run build` (rift-rewind-hackathon-aws/package.json:8)
- in `rift-rewind-hackathon-aws/`, setup or build, documented in its README: `yarn install` (rift-rewind-hackathon-aws/README.md:28)
- in `rift-rewind-hackathon-aws/`, documented in its README, run it when the task needs it: `yarn dev` (rift-rewind-hackathon-aws/README.md:31)
- in `rift-rewind-hackathon-aws/`, setup or build, documented in its README: `yarn build` (rift-rewind-hackathon-aws/README.md:34)
- in `rift-rewind-hackathon-aws/`, documented in its README, run it when the task needs it: `yarn preview` (rift-rewind-hackathon-aws/README.md:37)
- in `riot-api-cdk/`, test: `npm test` (riot-api-cdk/package.json:10)
- in `riot-api-cdk/`, build: `npm run build` (riot-api-cdk/package.json:8)
- in `riot-api-cdk/`, setup or build, documented in its README: `npm install` (riot-api-cdk/README.md:24)
- in `riot-api-cdk/`, setup or build, documented in its README: `npx cdk bootstrap --profile your-aws-profile` (riot-api-cdk/README.md:27)
- in `riot-api-cdk/`, deploy step in its README, run it only when the task says deploy: `npx cdk deploy --profile your-aws-profile` (riot-api-cdk/README.md:30)
- in `riot-api-cdk/`, documented in its README, run it when the task needs it: `bin/` (riot-api-cdk/README.md:49)
- in `riot-api-cdk/`, setup or build, documented in its README: `npm run build` (riot-api-cdk/README.md:74)
- in `riot-api-cdk/`, documented in its README, run it when the task needs it: `npm run watch` (riot-api-cdk/README.md:77)
- in `riot-api-cdk/`, documented in its README: `npm run test` (riot-api-cdk/README.md:80)
- in `riot-api-cdk/`, documented in its README, run it when the task needs it: `npx cdk diff --profile your-aws-profile` (riot-api-cdk/README.md:86)
- in `riot-api-cdk/`, documented in its README: `npx cdk synth` (riot-api-cdk/README.md:89)
- the README and other docs in this repo may name more commands than this list. read the section that matches the task before running one
- where this repo's README, AGENTS.md or other docs set a stricter rule (a human approval before merge, a release step, a protected file), that rule wins over this file

## when to stop and ask

only before a destructive step on something you did not create (deleting data, a resource, a branch or a file that
someone else made), or when the target differs from what the task said (another branch, account, host or
recipient). everything else in this file is already decided
