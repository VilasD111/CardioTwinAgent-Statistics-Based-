# Upload and archive
1. Confirm the author list in CITATION.cff and data redistribution licence.
2. Create a new GitHub repository named CardioTwinAgent. Keep it private until author approval and journal anonymity requirements are checked.
3. Extract the ZIP and upload the contents of the repository folder, including hidden .github and .gitignore files. Alternatively use Git: `git init`, `git add .`, `git commit -m "Initial research release"`, `git branch -M main`, `git remote add origin YOUR_REPOSITORY_URL`, `git push -u origin main`.
4. Verify the Actions checks. Create a release tag v1.0.0 after author approval.
5. Connect the repository to Zenodo and archive the release; add the actual DOI and repository URL to CITATION.cff and manuscript.
6. For anonymous review, use the separate anonymized archive and check metadata before sharing. Never use the named public repository as a blinded link.
