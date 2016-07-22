### Files needed:
1. Source code (in tarball)
2. Spec file

Note:
* Make sure the version numbers for the base directory in tarball (mtt-0.1/), tarball name (mtt-0.1.tar.gz), and inside dist/mtt.spec file (%define version 0.1) are the same.
* `rpmbuild` command requires a specific file structure in home directory if not specified in `~/.rpmrc` file

# Steps to build an RPM package.
1. `git clone https://github.com/open-mpi/mtt.git`
2. `cd mtt`
3. Create the tarball of source code with: `git archive --format=tar.gz --prefix=mtt-<version>/ master > dist/mtt-<version>.tar.gz`
4. `mkdir -p ~/rpmbuild/{BUILD,RPMS,SOURCES,SPECS,SRPMS}`
5. `cp ~/mtt/dist/mtt.spec ~/rpmbuild/SPECS && cp ~/mtt/dist/mtt-<version>.tar.gz ~/rpmbuild/SOURCES`
6. `rpmbuild -bb ~/rpmbuild/SPECS/mtt.spec`(-bs/-bb/-ba is build source/binary/all(both))
7. The results are in `~/rpmbuild/RPMS/`

### Useful websites
* https://fedoraproject.org/wiki/How_to_create_an_RPM_package
* https://wiki.centos.org/HowTos/SetupRpmBuildEnvironment
* http://www.cyberciti.biz/howto/question/linux/linux-rpm-cheat-sheet.php