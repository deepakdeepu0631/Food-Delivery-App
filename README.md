# Experiment 9 — Food Delivery CD Pipeline
macOS adaptation of the lab PDF. Requires Git, Jenkins Pipeline and Git plugins, and zip/unzip on the Jenkins agent. Use a macOS agent (single-node installation assumed).

Before creating or pushing a remote, obtain approval. Proposed repository: Food-Delivery-App. Configure a new Jenkins Pipeline job named Food-Delivery-CD-Pipeline, Definition: Pipeline script from SCM, SCM: Git, repository URL: approved GitHub URL, branch: */main, script path: Jenkinsfile. For private repositories use Jenkins-managed credentials. Click Build Now after approval. Staging is $HOME/jenkins-staging/Food-Delivery-App, where HOME belongs to the Jenkins agent. Only index.html is packaged; deployment overwrites that file without deleting unrelated files. No GitHub Actions or production deployment.

After first successful build, add Chicken Noodles (Rs. 150) before </body>, obtain approval to push, then run again. Verify the updated staging file. Capture repository files, SCM configuration, both build results and console logs, archived ZIP, and browser views of both deployed versions. No actual Jenkins build has been performed in the preparation environment.
