# my-cicd-course-repo
Repository for CI/CD course labs

PURPOSE:
The purpose of this repository is to demonstrate each component of an effective CI/CD pipeline. Through each week we have built this repo one component at a time, in the following order:

Week1:
Initial setup. We created a GitHub account and installed both GitHub Desktop and VSCode. We created a simple repository to practice making and saving changes in VSCode, then pushing those changes to GitHub, creating and merging pull requests. 

Week 2:
Introduced automated workflows with "Hello CI". It is a simple workflow that taught us the concept of kicking off automated workflows as a response to certain actions, such as a push to specific branches, or pull requests to certain branches. "Hello CI" effectively demonstrated this concept by echoing the message "Hello from CI" upon success.

Week 3:
Introduced code validation and testing. After creating a simple calculator application meant to both add and subtract two numbers, we used an automated workflow to confirm the actual output matched the expected output, else the test would fail, and indication would be given to let us know why the code was failing.

Week 4:
Introduced build artifacts. Weeks 1-3 gave use code that is useful and functions as expected, this week gives us a way to package that code into something reusable. This acts as a sort of checkpoint or snapshot of our progress so far. Our artifact is in the form of a .zip file. 

Week 5:
Introduced security testing. The code works as expected and can be reused via our artifact, now it's time to ensure secure coding best practices are being followed. This weak intentionally introduced unsafe code into our repository to visualize the security scan's output. We then fixed the code and rescanned to ensure the scans showed no findings. The security scan not only identified the issues, but also provided severity ratings and gave some fix text to help us remediate the findings.

Week 6:
Introduced build releases. Weeks 1-5 gave us code that works as expected, is safe, and reusable. We created a release with V1.0.0, giving users access to a known-good version of the software in this repository. This gives us the ability to continue to experiment and modify the code in this repository while others can continue to use the stable release as needed.

SUMMARY:
These past six weeks have effectively demonstrated the usefulness of a CI/CD pipeline. Through the use of GitHub, GitHub Desktop, and VSCode, we have created multiple scripts, YAML files, and documentation like this README file that work together to perform a task (the calculator.py script), then trigger the workflow (usually on a push or pull request to specified repositories), to ensure the code functions as expected, run a security scan against the code, and build an artifact to provide reusable code, all of which lets the user know everything in the repository works as each GitHub Action check is passed. 