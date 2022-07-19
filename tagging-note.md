# Version

Name convention: https://github.com/ESCOMP/CTSM/wiki/Tag-naming-conventions
branch_tags/ctsm5.2.mksurfdata.n02_ctsm5.1.dev099

<branchname>.n02_mizuRoute<version>
 
Example
cesm-coupling.n00_v2.0.1

n00 - first tag in that branch.  How long that tag in branch



# git commands to tag the commit with version name (tag_name)
```bash
git checkout <branch_name>
git tag -a <tag_name>
git push <remote_name> <tag_name>
```

e.g.,
```bash
git checkout main
git tag -a v1.2.2
git push ESCOMP v1.2.2
```

The "-a" means an annotated tag that has you add the description of what you are doing. This is recommended for tags. Without -a flag, tag will be "unannotated" or "lightweight" tags. Annotated tags are better because they also do a commit for them. So you see a hash for the specific commit in the commit log for the tag, and not just a pointer to the commit the tag points to. Doing a "git describe" also shows the annotated tag that it's closest to by default. You can add arguments to see it for lightweight tags, but you have to add it.

Then you push it to the upstream remote repository(so here there is a remote setup for ESCOMP to goto ESCOMP/mizuroute.git.

release is for more stable more highly tested configurations. For CTSM we only release public versions that we tag as "release-*". You can also tag a release as "pre-release" which we do for release tags that aren't in a CESM release version.