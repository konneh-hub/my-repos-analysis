# Repository Analysis: Quiz-Game

- **Repository:** [konneh-hub/Quiz-Game](https://github.com/konneh-hub/Quiz-Game)
- **Branch reviewed:** `master`
- **Visibility:** Private
- **Review type:** Static source, project configuration, repository history and structure review
- **Reviewed branch head:** `11d4fa0cf29cb87808e8cd4f385b7636fdaa003d`
- **Runtime/build status:** Not executed; this report does not claim a successful build or test run.

## 1. Executive summary

Quiz-Game is a small C# Windows Forms football-trivia desktop application targeting .NET Framework 4.7.2. The visible implementation presents football questions, four answer buttons, a score counter and a percentage at the end of the quiz.

The repository contains two copies/variants of form source files: root-level `Form1.cs` and `Form1.Designer.cs`, and another set under `Quiz Game/`. The project file, however, references the form source and designer files through a relative path that escapes the repository and points to a Desktop folder. This is the most important technical issue because a fresh clone may not contain the referenced files at the expected external location.

**Overall assessment:** A beginner-level Windows Forms quiz prototype with a clear basic purpose, but it needs project-file cleanup and quiz-flow corrections before it can be considered portable and reliable.

## 2. Technology and structure

- Language: C#.
- UI framework: Windows Forms.
- Target framework: .NET Framework 4.7.2.
- Project type: Windows executable (`WinExe`).
- Entry point: `Quiz Game/Program.cs`, which starts `Form1`.
- Main quiz logic: `Form1.cs` and a second copy at `Quiz Game/Form1.cs`.
- UI designer and resources: Windows Forms designer files and embedded resource files.
- Data storage: No database or persistent score storage is visible in the inspected project.
- Automated tests: No test project or test files were present in the inspected repository tree.

## 3. Main functionality

The form code defines the current question number, correct answer, score, percentage and total question count. The `askQuestion` method selects a question, changes the picture and question text, fills four answer buttons and sets the correct answer index. `CheckAnswerEvent` reads the clicked button's `Tag`, increments the score for a correct response, and advances to the next question.

The root-level `Form1.cs` contains nine question cases and sets `totalQuestion = 9`. The nested `Quiz Game/Form1.cs` contains five question cases and sets `totalQuestion = 5`. These versions are inconsistent.

## 4. Findings

### High priority — project references point outside the repository

In `Quiz Game/Quiz Game.csproj`, the Compile and EmbeddedResource entries reference paths such as:

```xml
<Compile Include="..\..\..\..\Desktop\Football quiz\Form1.cs">
<Compile Include="..\..\..\..\Desktop\Football quiz\Form1.Designer.cs">
<EmbeddedResource Include="..\..\..\..\Desktop\Football quiz\Form1.resx">
```

These paths resolve outside the repository. The repository itself contains form files, but the project file does not reference those checked-in copies. This creates a portability/build risk on another computer or after a clean clone.

**Recommendation:** Choose one authoritative set of form files inside the project directory, update the project file to include those local files, and remove duplicate/unreferenced copies only after confirming which version is intended. Do not delete files before checking the solution in Visual Studio.

### High priority — question count and source versions disagree

The root form has nine questions while the nested form has five. The project file's external path means the actual compiled form may be a third copy located on the original developer's machine.

**Recommendation:** Establish one source of truth for the quiz questions and ensure `totalQuestion` is derived from the same question collection rather than manually maintained in a separate variable.

### Medium priority — question reset and indexing are fragile

At the end of the quiz, the code sets `questionNumber = 0`, calls `askQuestion(0)` (which has no matching case), then increments and loads question 1. This happens to return to the first question, but it relies on an invalid intermediate question number and is difficult to maintain.

**Recommendation:** Move restart logic into a dedicated method that resets score and question index, then explicitly loads the first question.

### Medium priority — answer handler assumes button sender and valid tag

The handler casts `sender` to `Button` and converts its `Tag` to an integer without checking for null, wrong sender type or invalid tag data.

**Recommendation:** Validate the sender and tag, and ensure every answer button has a valid tag from 1 to 4 in the designer.

### Medium priority — no visible test coverage

No automated tests were found in the repository tree. The current implementation has testable rules: answer correctness, scoring, percentage calculation, question progression and restart behavior.

**Recommendation:** Extract quiz state and scoring into a small class independent of WinForms controls, then add unit tests for correct/incorrect answers, final-question handling, percentage calculation and restart.

### Low priority — documentation is insufficient

The README contains only the title `Quiz Game`.

**Recommendation:** Add a concise overview, prerequisites, how to open/build/run in Visual Studio, quiz rules, screenshots and known limitations.

## 5. Repository activity

The GitHub API returned three commits on the reviewed branch:

- `b19ed45` — “Add .gitattributes, .gitignore, and README.md.”
- `c926ee4` — “Add project files.”
- `11d4fa0` — “Add files via upload.”

All three are dated 21 July 2025. The returned commit author names include two identities: `Code4Good@etusl` and `Mohamed Kortu Konneh`.

The branch endpoint returned one branch, `master`. The pull-request endpoint returned no PRs. This is a snapshot of the API results available during this review, not proof that no collaboration occurred outside GitHub PRs or under other identities.

## 6. Recommended improvement order

1. Fix the project file so all compile and resource paths resolve within the repository.
2. Decide whether the five-question or nine-question version is authoritative and remove ambiguity.
3. Refactor question data into one collection and derive the question count from it.
4. Correct the restart flow and validate answer button tags.
5. Add unit tests for scoring and question progression.
6. Improve the README and add a screenshot/build guide.
7. Build and manually test from a fresh clone on a Windows machine with the required .NET Framework developer pack.

## 7. Review conclusion

The project demonstrates a basic football quiz using Windows Forms, but its current repository structure is not reliably portable because the project file references source and resource files outside the repository. The duplicate form versions also make it unclear which question set is actually compiled.

The next best step is to repair the project-file references and establish one authoritative quiz implementation before adding new features.

**Evidence limitation:** This report is based on the GitHub repository tree, README, C# source copies, project file, application configuration, branch list and commit/PR API results. No local Visual Studio build, runtime test, or execution of the separate portfolio analyzer was performed for this repository.
