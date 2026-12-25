# Building and running

JEmu is a plain Maven project for **Java 26**; it needs no libraries besides Swing and Java Sound (JUnit 5 for the tests).

```
mvn package                      # compile, run the tests, build target/jemu-<version>.jar
mvn exec:java                    # start the window org.jemu.JEmu to choose a machine
mvn exec:java -Dexec.args=c64    # start one machine directly
java -cp target/classes org.jemu.JEmu --list
```

The ids are `uc2000`, `busicom`, `altair`, `zx81`, `spectrum`, `kim1`, `c64`, `vectrex`, `sms` and `cpm`; further arguments go to the machine (e.g. a file to load).

**NetBeans** (or another IDE with Maven support): open the folder with `pom.xml` as a project. *Run Project* starts `org.jemu.JEmu`; an id under *Project Properties → Run → Arguments* starts a machine directly. If the IDE shows errors that the build doesn't, its index is out of date – *Scan for external changes* helps.

The build also assembles the UC-2000 games in `apps/**/*.asm` with JEmu's own assembler into `target/classes` (phase `process-classes`), so the watch's window and the tests find them as `/name.bin`.

The compiler runs with `-Xlint:all,-serial,-this-escape`; new code should compile without warnings (newer javac versions also warn about doc comments that belong to nothing).

## ROMs

Most machines need ROMs that are not in the repository. JEmu looks for them on the class path first (so they can be put into `src/main/resources` for a private build – the paths are ignored by Git) and otherwise asks for the file once and remembers it. Which file goes where: [ROMs and licences](ROMs-and-Licences).

## Releases

```
git tag v1.5.0 && git push origin v1.5.0
```

The workflow `.github/workflows/release.yml` builds on Linux, macOS and Windows with `packaging/package.sh`: Maven with the profile `release` (which leaves the ROMs that may not be distributed out of the jar, and fails if one slips in), then `jpackage` with a trimmed Java runtime. The results are `JEmu-macOS.dmg` (Apple silicon, unsigned), `JEmu-Windows.zip`, `JEmu-Linux.tar.gz` and `jemu.jar`; the release text comes from `packaging/release-notes.md`. The version comes from the tag (`-Drevision=…`; jpackage on macOS needs a first number above 0). *Run workflow* on the Actions page builds the files without making a release; `packaging/package.sh 1.5.0` does the same locally.

Before tagging: update `packaging/release-notes.md` and the README; the website ([jemu.org](https://jemu.org), separate repository) links to `releases/latest`, so its download buttons follow by themselves.
