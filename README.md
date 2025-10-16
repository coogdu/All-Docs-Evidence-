# AllDocs repository bundle

This bundle contains SHA256 manifests for all files under AllDocs along with instructions to create a Git repository locally on Android using Termux.

## Structure
- AllDocs/                original files
- MANIFEST.sha256.csv     machine readable
- MANIFEST.sha256.json    machine readable
- SHA256SUMS.txt          sha256sum format

## Verify checksums (Termux)
1. Install core tools:
   pkg update
   pkg install coreutils

2. Extract the AllDocs_repo_bundle.zip somewhere, then run from the directory that contains SHA256SUMS.txt:
   sha256sum -c SHA256SUMS.txt

## Create a Git repository (Termux)
1. Install git:
   pkg install git

2. Initialize and commit:
   git init
   git add AllDocs SHA256SUMS.txt MANIFEST.sha256.csv MANIFEST.sha256.json README.md
   git commit -m "Initial commit with SHA256 manifests"

3. Optional push to remote:
   git branch -M main
   git remote add origin <your-remote-url>
   git push -u origin main
