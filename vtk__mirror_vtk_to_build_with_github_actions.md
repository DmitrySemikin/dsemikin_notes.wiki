[Home](home) / [Notes on VTK](notes_on_vtk)

----------

# Mirror VTK Repo to build with GitHub Actions #

Instructions to mirror repo (also on github): [https://docs.github.com/en/free-pro-team@latest/github/creating-cloning-and-archiving-repositories/duplicating-a-repository#mirroring-a-repository-in-another-location](https://docs.github.com/en/free-pro-team@latest/github/creating-cloning-and-archiving-repositories/duplicating-a-repository#mirroring-a-repository-in-another-location)


```
git clone --mirror https://gitlab.kitware.com/vtk/vtk.git vtk-mirror-for-github.git
cd vtk-mirror-for-github.git
git remote set-url --push origin https://github.com/DmitrySemikin/vtk-mirror.git
```

Now we can do

```
git fetch --prune
git push
```

note, that the second, will automatically do `git push --mirror`, because config has `remote.origin.mirror` set to `true`.

Actual mirror repo: [https://github.com/DmitrySemikin/vtk-mirror](https://github.com/DmitrySemikin/vtk-mirror)

----------

[Home](home) / [Notes on VTK](notes_on_vtk)
