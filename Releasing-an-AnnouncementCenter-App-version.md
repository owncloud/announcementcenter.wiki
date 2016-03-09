1. Increase the version in `appinfo/info.xml` and commit to stable branch

2. Tag the release:
  ```
  git tag -a v1.1.1 -m "Tagging the 1.1.1 release."
  ```

3. Copy the folder and remove development folders:

  ```sh
  rm -rf ~/packaging/
  mkdir ~/packaging/
  cp -R . ~/packaging/announcementcenter/
  rm -rf ~/packaging/announcementcenter/docs/
  rm -rf ~/packaging/announcementcenter/l10n/templates/
  rm -rf ~/packaging/announcementcenter/l10n/.tx/
  rm -rf ~/packaging/announcementcenter/tests/
  rm -rf ~/packaging/announcementcenter/.git
  rm -rf ~/packaging/announcementcenter/.github
  rm ~/packaging/announcementcenter/l10n/l10n.pl
  rm ~/packaging/announcementcenter/CONTRIBUTING.md 
  rm ~/packaging/announcementcenter/README.md 
  rm ~/packaging/announcementcenter/.gitattributes 
  rm ~/packaging/announcementcenter/.gitignore 
  rm ~/packaging/announcementcenter/.scrutinizer.yml 
  rm ~/packaging/announcementcenter/.travis.yml
  ```

4. **9.0 only:** Sign the app:
  ```
  ../../occ integrity:sign-app --privateKey=.../announcementcenter.key --certificate=.../announcementcenter.crt --path=.../packaging/announcementcenter
  ```

5. Zip the folder:
  ```
  cd ~/packaging/
  zip -r announcementcenter-1.1.1.zip .
  cd -
  ```

6. Push the tag and the stable branch:
  ```
  git push origin v1.1.1 stable9
  ```

7. Add the zip from packaging to the tag.

8. Update changelog and download link in the appstore: https://apps.owncloud.com/content/show.php/Announcement+Center?content=173921

9. Ask Lukas for Approval/Official flag on the appstore :beers:

10. Announce on twitter :mega: