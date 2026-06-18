# Publishing Workflow Notes

Important: This file is only a private preparation note. Delete it from the
website folder before publishing the site to GitHub Pages, unless you deliberately
want these notes to be public.

## Goal

Publish only the website folder as a public GitHub Pages site, while keeping all
other GitHub material private.

The website folder is:

```text
C:\Users\noeldeke\Dropbox\Github\Website Georg GitHub\georg-noldeke.github.io
```

Only the contents of this folder should be uploaded to the website repository.
Do not upload the parent Dropbox/Github folder.

## What Codex Can Do

Codex can prepare the website folder so it is safe to publish:

- keep only the website files in `georg-noldeke.github.io`;
- check links and local PDFs/images;
- remove private, migration, or audit files;
- create a publish-ready `.zip` for upload through the GitHub web interface;
- update text, photo crop, links, CV, PDFs, and README;
- verify the local preview before publication.

Codex cannot safely do these without your GitHub login/session:

- create your GitHub account;
- create the repository on GitHub;
- decide whether the repository should be public or private;
- push the site to GitHub;
- configure GitHub Pages in your GitHub account;
- configure a custom domain.

## What You Need To Do On GitHub

1. Go to `https://github.com` and sign in.
2. Confirm your GitHub username.
3. Create a new repository:
   - Click the `+` button near the top right.
   - Choose `New repository`.
   - Repository name: `georg-noldeke.github.io`.
   - Visibility: choose `Public`, unless you have a GitHub paid plan and
     specifically want the repository itself to be private. The website will
     still be public.
   - Do not add extra template files, or overwrite them later with the website
     files.
4. Upload only the contents of:

   ```text
   C:\Users\noeldeke\Dropbox\Github\Website Georg GitHub\georg-noldeke.github.io
   ```

5. In the repository on GitHub, go to `Settings` -> `Pages`.
6. Under `Build and deployment`, choose:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/ root`
   - Save.
7. Wait a few minutes. Publication can take up to about 10 minutes.
8. Visit:

   ```text
   https://georg-noldeke.github.io
   ```

## Privacy Rule

Assume that every file in the published website repository can become public.
Other GitHub repositories can remain private. The key is not to mix private
material into the `georg-noldeke.github.io` repository.

Before upload, remove this file:

```text
PUBLISHING_WORKFLOW_NOTES.md
```

Also ask Codex to do one final pre-publication scan for any private or temporary
files.
