A few notes about how I created this unified JMatIO repository.

1. Create the authors map as `jmatio-authoraliases`
    ```
    wgradkowski = Wojciech Gradkowski <wgradkowski@gmail.com>
    (no author) = Unknown <unknown@unknown.invalid>
    root = Unknown <unknown@unknown.invalid>
    kundeng06 = Kun Deng <unknown@unknown.invalid>
    tkutz = Tim Kutz <unknown@unknown.invalid>
    ```

2. Convert the old [sourceforge history](http://sourceforge.net/p/jmatio/code/HEAD/tree/):

    ```
    git svn clone --stdlayout --prefix=origin/ --authors-file=jmatio-authoraliases http://svn.code.sf.net/p/jmatio/code/ jmatio
    cd jmatio
    ```

3. Pull in the GitHub history.

    `git pull git@github.com:gradusnikov/jmatio.git`

4. Look through lots of history...(luckily I did this part for you already...), note that [r100](http://sourceforge.net/p/jmatio/code/100/tree/) is essentially [cca839](https://github.com/clokep/jmatio/commit/cca8399a970aee98bcc0415795205ba7b17bfa4d), with some file moves. And that [r69](http://sourceforge.net/p/jmatio/code/69/tree/) is the parent of [r78](http://sourceforge.net/p/jmatio/code/78/tree/) (this is the `kd` branch). (I doubt the second hashes below would be the same if someone else did it.)

    ```
    # Move files around so the revisions mostly match.
    git mv JMatIO/* .
    git mv JMatIO/.* .
    mkdir -p src/main/java
    git mv prod/* src/main/java/
    mkdir -p src/test/java
    git mv test/com/ src/test/java/
    mkdir -p src/test/resources
    git mv test/* src/test/resources/
    # Hand modify build.xml to point to the new paths.
    git commit --all -m "Prepare for graft."

    git rm -r *
    git checkout cca8399a970aee98bcc0415795205ba7b17bfa4d -- *
    # You'll notice there's only a couple dozen actual changes at this point.
    git commit -m "Graft commit to cca8399."

    # Fix the parent of the kd branch: replace d52aece with 86da1d.
    git replace d52aece8a31efbf6a0db1f4c0b21dbca8f75a809 86da1dcd7df8b2dab556a6873476e19633614456

    # Fix the parent of the GitHub branch: replace foo with a new commit, foo.
    git replace cca8399a970aee98bcc0415795205ba7b17bfa4d 78d456fb065bd9f9356a7b2a8d9cbf79a0675871
    ```

5. Pushing the `replace` refs (I had to do this, you don't need to!)

    `git push origin 'refs/replace/*'`

6. Pull the `replace` refs (you do this part!)

    `git fetch origin 'refs/replace/*:refs/replace/*'`

7. Add tags by downloading the zips and checking the corresponding versions. Use something like:

    ```
    git checkout <some rev>
    diff -ruw JMatIO/prod <wherever the unzipped download was>/src
    ```

    The actual tags I made:
    ```
    git tag 0.1-alpha a73fa2d71656821cf4e24a13fd662faf42ebfdcb
    git tag 0.2 4faf802e7f4053179717b9dc71f2832fc3e9a7ad
    git tag 0.2-update-2 91325b4a2877664c6bad4a7d4e9d2e5ed0014111
    git tag 0.3 2d568f5a3c55d0883261921ff634d61274bea44e
    git push --tags
    ```