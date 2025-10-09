# COMMANDS: initialize locally and push to GitHub

> Target repository: https://github.com/robertmlayne/layneip-examiner-graph

## Option A: Git only (HTTPS)
```powershell
# From the extracted folder:
cd .\examinergraph-scaffold

git init
git add .
git commit -m "chore(init): scaffold ExaminerGraph repository"
git branch -M main
git remote add origin https://github.com/robertmlayne/layneip-examiner-graph.git
git push -u origin main
```

## Option B: Git only (SSH)
```powershell
cd .\examinergraph-scaffold
git init
git add .
git commit -m "chore(init): scaffold ExaminerGraph repository"
git branch -M main
git remote add origin git@github.com:robertmlayne/layneip-examiner-graph.git
git push -u origin main
```

## Option C: GitHub CLI (creates remote if needed and pushes)
```powershell
# Requires GitHub CLI: https://cli.github.com/
cd .\examinergraph-scaffold
git init
git add .
git commit -m "chore(init): scaffold ExaminerGraph repository"
git branch -M main
gh repo create robertmlayne/layneip-examiner-graph --private --source . --remote origin --push -y
```

## After push
```powershell
# Optional: enable Git LFS if you will track large model/data files
git lfs install
git lfs track "*.bin" "*.pt" "*.onnx"
git add .gitattributes
git commit -m "chore(lfs): track large artifacts"
git push
```
