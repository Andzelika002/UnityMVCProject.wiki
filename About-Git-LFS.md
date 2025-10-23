## Git LFS (Large File Storage)
Git LFS (Large File Storage) is an extension to Git that allows you to version large files (such as game assets, textures, models, or videos) without bloating your repository.
Instead of storing large files directly in Git, LFS replaces them with lightweight pointers, while the actual file data is stored on a remote LFS server.

## ⚙️ Key Features:
* Keeps your Git repository fast by avoiding large binaries in commits.
* Stores large files (e.g., .psd, .png, .fbx, .wav, .mp4) outside the main Git repo.
* Fully integrated with Git commands (git add, git commit, git push, etc.).
* Works seamlessly with GitHub, GitLab, Bitbucket, and custom LFS servers.

## 🧠 How It Works:
When you track a file type with Git LFS:
1. Git LFS replaces the actual file with a small pointer file (.gitattributes keeps track of these).
2. When you push, Git uploads the real large file to the LFS server.
3. When someone clones or pulls, Git LFS automatically downloads the correct large file versions.

## 🔽 Installation:

1. Install Git LFS (if not already)

`git lfs install`

2. Track common Unity asset types

`git lfs track "*.psd" "*.tga" "*.png" "*.jpg" "*.jpeg" "*.tiff" "*.exr" "*.fbx" "*.obj" "*.blend" "*.unitypackage" "*.mp3" "*.wav" "*.ogg" "*.mp4" "*.mov" "*.ttf" "*.otf"`

3. Commit tracking rules

`git add .gitattributes`

`git commit -m "Add Git LFS tracking for large binary assets"`

## 🧰 Common Commands:

`git lfs track "*.ext"` Start tracking specific file types.

`git lfs untrack "*.ext"` Stop tracking file types.

`git lfs ls-files` List all files tracked by LFS.

`git lfs status` Show LFS-tracked files’ status.

`git lfs pull` Download all LFS files for the current revision.

`git lfs fetch --all` Fetch all LFS files for all branches.

`git lfs prune` Remove old/unreferenced LFS files locally.

### Read more: [Git LFS Official Docs](https://git-lfs.com/)