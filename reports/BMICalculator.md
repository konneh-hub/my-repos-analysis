# Repository Analysis: BMICalculator

- **Repository:** [konneh-hub/BMICalculator](https://github.com/konneh-hub/BMICalculator)
- **Branch reviewed:** `master`
- **Visibility:** Public
- **Review type:** Static source, project configuration, repository structure and Git activity review
- **Reviewed branch head:** `8dfc7967a926c2837efbab509728adaaa319edd1`
- **Runtime/build status:** Not executed; no successful build or test run is claimed.

## 1. Executive summary

BMICalculator is a small C# Windows Forms desktop application that calculates Body Mass Index from a user's weight in kilograms and height in metres. It displays a BMI value and a weight-category label, and provides Calculate, Clear and Exit buttons.

The repository has a conventional Visual Studio solution layout. The project file references the checked-in form, designer and resource files using paths inside the project, so the external-file reference problem found in the previous Quiz-Game repository was not observed here.

**Overall assessment:** A straightforward beginner-level BMI calculator with basic positive-number validation and a simple user interface. The core calculation is present, but category boundaries, input parsing, exception handling, test coverage and documentation should be improved.

## 2. Technology and structure

- Language: C#.
- UI framework: Windows Forms.
- Target framework: .NET Framework 4.7.2.
- Project type: Windows executable (`WinExe`).
- Solution: `BMICalculator.sln`.
- Main form logic: `Form1.cs`.
- UI layout and event wiring: `Form1.Designer.cs`.
- Application entry point: `Program.cs`.
- Configuration: `App.config`.
- Data storage: No database or persistent calculation history is present in the inspected tree.
- Automated tests: No test project or test files were found in the inspected tree.

## 3. How the application works

1. The application starts from `Program.Main()` and opens `Form1`.
2. The user enters weight in kilograms and height in metres.
3. Clicking **Calculate BMI** triggers `btnCalculate_Click`.
4. The handler parses both values as doubles and rejects values less than or equal to zero.
5. It calculates BMI using:

   `BMI = weight / (height * height)`

6. It selects a category and displays the BMI rounded to two decimal places.
7. **Clear** empties both input fields and the result label.
8. **Exit** closes the application.

The designer file confirms that the UI has weight and height labels/text boxes, a result label, and the three buttons with their event handlers wired.

## 4. Findings

### Medium priority — category boundary conditions

The code currently uses:

- Underweight: BMI < 18.5
- Normal weight: BMI < 24.9 after the underweight check
- Overweight: BMI < 29.9 after the normal check
- Obese: all remaining values

This makes values from 24.9 up to but not including 29.9 fall into the Overweight category, and values from 29.9 upward into Obese. Common adult BMI category boundaries are typically expressed as under 18.5, 18.5 to under 25, 25 to under 30, and 30 or above. The current use of 24.9 and 29.9 creates avoidable boundary inconsistencies.

**Recommendation:** Use explicit consistent comparisons such as `bmi < 18.5`, `bmi < 25.0`, and `bmi < 30.0`, and document that the categories are general adult screening ranges rather than a diagnosis.

### Medium priority — culture-dependent numeric parsing

The code uses `double.Parse(txtWeight.Text)` and `double.Parse(txtHeight.Text)`. Parsing can behave differently depending on the Windows regional decimal separator. For example, users may enter a decimal with a comma or a period depending on locale.

**Recommendation:** Use `double.TryParse` with a clearly selected culture policy, show an input-specific validation message, and ensure the displayed instructions explain the expected decimal format.

### Medium priority — overly broad exception handling

The calculate handler uses a bare `catch` block. It converts any exception into the same generic message, potentially hiding programming errors unrelated to invalid input.

**Recommendation:** Prefer `TryParse` so expected invalid-input cases do not require exceptions. If exceptions remain necessary, catch only expected exception types and log unexpected errors appropriately.

### Medium priority — limited validation and usability

The code rejects non-positive values, which is useful, but it does not explicitly reject non-finite numeric values or impose reasonable input bounds. The UI labels units correctly (kg and m), but it does not visibly explain the required decimal format or the limitations of BMI.

**Recommendation:** Validate finite, plausible input values; set an explicit tab order; focus the first invalid field; and add a short note that BMI is a screening measure and does not directly measure body fat or diagnose health conditions.

### Medium priority — no automated tests

No test project was found. The calculation and classification logic can be separated from the form and tested independently.

**Recommendation:** Add unit tests for the BMI formula, invalid/zero/negative inputs, category boundaries (18.5, 25.0 and 30.0), rounding and locale-aware parsing.

### Low priority — minimal documentation

The README contains only the title `BMICalculator`.

**Recommendation:** Document the application's purpose, prerequisites, supported units, how to open/build/run the solution in Visual Studio, the BMI formula, category boundaries and limitations. Add a screenshot if available.

## 5. Repository configuration and portability

The project file includes `Form1.cs`, `Form1.Designer.cs`, `Program.cs`, `Form1.resx` and the Properties resources using repository-relative paths. No reference to an external Desktop folder was found in the inspected project file.

The repository therefore appears more self-contained than Quiz-Game based on the checked-in project configuration. A clean Visual Studio build is still required to confirm that the solution compiles on another machine.

## 6. Repository activity

The GitHub API returned two commits on the reviewed branch:

- `6fcf9e7` — “Add .gitattributes, .gitignore, and README.md.”
- `8dfc796` — “Add project files.”

Both are dated 31 July 2025. The returned commit author identity is `momoh`.

The branch endpoint returned one branch, `master`. The pull-request endpoint returned no PRs. These are the API results available during this review and do not establish whether development activity occurred outside GitHub PRs or under other identities.

## 7. Recommended improvement order

1. Correct the BMI category comparisons and add tests for all boundaries.
2. Replace `double.Parse` and broad catch with robust, culture-aware `TryParse` validation.
3. Add sensible input limits and clear field-specific validation.
4. Separate BMI calculation/category logic from the Windows Forms event handler.
5. Add unit tests for calculation and classification.
6. Improve the README and include a screenshot and build instructions.
7. Build and manually test the solution from a fresh clone on Windows with the .NET Framework 4.7.2 developer pack.

## 8. Review conclusion

BMICalculator implements its main purpose with a small, understandable Windows Forms codebase. The solution and project files reference local repository files, which is a positive portability signal. The main correctness issue found in the inspected code is the use of 24.9 and 29.9 as category cut-offs rather than consistent 25.0 and 30.0 boundaries. Input parsing and test coverage are the next priorities.

**Evidence limitation:** This report is based on the GitHub repository tree, README, C# form logic, designer file, program entry point, project file, application configuration, branch list and commit/PR API results. No local Visual Studio build, runtime test, or execution of the separate portfolio analyzer was performed for this repository.
