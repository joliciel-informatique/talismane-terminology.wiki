The Talismane Terminology Extractor is currently available in French and English.

Before beginning, make sure you follow the [Talismane installation instructions](https://github.com/urieli/talismane/wiki/Setup).

## Prerequisites

* Recent Linux operating system, or Windows 10 Professional
* Docker Compose: https://docs.docker.com/compose/install/
* Java 1.11+: https://jdk.java.net/
* Make (see below).
* A text editor (Sublime Text, Notepad++, etc._)

To install `make` on Windows:
* Install [chocolatey](https://chocolatey.org/install)
* From the PowerShell, run `choco install make`

## Installing Talismane terminology extractor

Download the most recent release from https://github.com/joliciel-informatique/talismane-terminology/releases

The file you want will be the asset titled `talismane-terminology-distribution-[VERSION]-bin.zip`.

After you download the distribution, unzip it, and copy the contents into your Talismane install directory.

Now, install the database using docker-compose.

In the command-line, navigate to the directory where you unzipped the software.

Using make (assuming you managed to install it):
```
make start-dep
make create-schema
```

Without make on Windows (hopefully you won't need this):
```
docker-compose -p TALISMANE_TERMINOLOGY -f docker-compose/deps.yml build
docker-compose -p TALISMANE_TERMINOLOGY -f docker-compose/deps.yml up -d
docker-compose -p TALISMANE_TERMINOLOGY -f docker-compose/runner.yml build flyway
setx POSTGRES_HOST "postgres"
setx POSTGRES_PORT "5432"
setx POSTGRES_USER "talismane"
setx POSTGRES_PASSWORD "talismanepassword"
setx POSTGRES_DATABASE "terms-test"
docker-compose -p TALISMANE_TERMINOLOGY -f docker-compose/runner.yml run -T flyway
setx POSTGRES_DATABASE "terms"
docker-compose -p TALISMANE_TERMINOLOGY -f docker-compose/runner.yml run -T flyway
```

<h2>Directory structure</h2>

The following is the suggested directory structure for executing the Talismane terminology extractor:
<pre>
|talismane-X.X.X
-|talismane-core-X.X.X-shaded.jar
-|talismane-term-extractor-X.X.X-shaded.jar
-|talismane-term-viewer-X.X.X-shaded.jar
-|frenchLanguagePack-X.X.X.zip
-|englishLanguagePack-X.X.X.zip
-|examples (containing files required to run examples)
-|conf (containing configuration files)
--|talismane-en-X.X.X.conf
--|talismane-fr-X.X.X.conf
-|docker-compose (containing the files required to setup the database using docker-compose)
-|Makefile (a make file to simplify running docker-compose on Linux)
-|corpus (containing the raw files being analysed, arranged in subfolders by project)
-|analysis (containing syntax-analysed files)
-|logs (containing log files)
</pre>

<h2>Syntax analysis</h2>

The first step in terminology extraction is syntax analysis. During this step, Talismane analyses the syntax of a raw text file, and stores its syntax analysis results in another file, using the CoNLL-X format.

First, make sure you have prepared a text file out of which you want to extract terminology (Talismane can currently only analyse raw text files).

Place a file you want to analyse in a subdirectory of the <tt>corpus</tt> directory, and open a command console, navigate to the Talismane directory, and run the following command.

<pre>
java -Xmx1G -jar -Dconfig.file=conf/talismane-fr-[VERSION].conf talismane-core-[VERSION]-shaded.jar --analyse --sessionId=fr --inFile=c:/data/input/frTest.txt --outFile=c:/data/output/frTest.tal --builtInTemplate=with_location --logConfigFile=examples/conf/logback.xml
</pre>

Options:
<ul>
<li>builtInTemplate=with_location: this is required for terminology extraction to work</li>
</ul>

In order to ensure that progress is being made, you can look at the log files generated in the <tt>logs</tt> directory, or else you can look at the syntax analysis file generated in the path indicated by the <tt>outFile</tt> parameter above. Make sure you open these files with an editor which does not lock the files, such as Notepad++.

<h2>Terminology extraction</h2>

Once syntax analysis is complete, you can procede to terminology extraction. During this step, Talismane analyses the syntax analysis file, and extracts term candidates, currently defined as contiguous noun phrases. These terms are stored in the database created above.

The command for terminology extraction is as follows.

<pre>
java -jar talismane-term-extractor-[VERSION]-shaded.jar --sessionId=fr --inFile=c:/data/output/frTest.tal --projectCode=frenchTest
</pre>

Options:
<ul>
<li>sessionId: `fr` for French, `en` for English
<li>inFile: taken as the outFile argument of the previous command</li>
<li>projectCode: an arbitrary project code used to identify this project downstream.</li>
</ul>

<h2>Terminology viewing and selection</h2>

Finally, you can view and select term candidates using the following command:

<pre>
java -jar talismane-term-viewer-[VERSION]-shaded.jar 
</pre>

When the window opens, the first thing you want to do is go to Settings→Preferences.

You need to enter the following items:

* Database Project Code: Enter the project code chosen during terminology extraction 
* CSV Separator: Enter the CSV separator used by your system (comma for English operating systems, semicolon for French).</li>
* Editor: optionally, enter the path to a text editor used to open files in the corpus.
  * Example for Notepad++ on Windows: `C:\Program Files\Notepad++\notepad++.exe`
  * Example for Sublime Text on Windows: `C:\Program Files\Sublime Text\subl.exe`
  * Example for Sublime Text on Linux: `/usr/bin/subl`
* Arguments: optionally, arguments used to tell the editor which filename, line and column to navigate to.
  * Example for Notepad++: ` -n%line -c%column %file`
  * Example for Sublime Text: ` %file:%line:%column`

Make sure you push the OK button.

Then, go to File→Open Database...

At this point, the terms you extracted should appear. If none appear, lower the minimum frequency, and reload.

You can now navigate among terms, mark terms that interest you, show only marked terms, and then export them for usage in another software package.


