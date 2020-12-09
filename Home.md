The Talismane Terminology Extractor is currently available in French and English.

Before beginning, make sure you follow the [Talismane installation instructions](https://github.com/urieli/talismane/wiki/Setup).

## Prerequisites

* Docker Compose: https://docs.docker.com/compose/install/
* Java 1.11+: https://jdk.java.net/
* A text editor (Sublime Text, Notepad++, etc._)

## Installing Talismane terminology extractor

Download the most recent release from https://github.com/joliciel-informatique/talismane-terminology/releases

The file you want will be the asset titled `talismane-terminology-distribution-[VERSION]-bin.zip`.

After you download the distribution, unzip it, and copy the contents into your Talismane install directory.

Now, install the database using docker-compose.

In the command-line, navigate to the directory where you unzipped the software.

In Linux:
```
make start-dep
make create-schema
```

On Windows:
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

In order for the Talismane Terminology Extractor to function correctly, you need to place the corpus being analysed in a sub-folder and not move it again afterwards. This is so that Talismane can always find the original files from which terms were extracted.

It is suggested that you create the following structure:
<pre>
|talismane-X.X.X
-|talismane-core-X.X.X.jar
-|other jar files
-|lib (containing dependencies)
-|examples (containing files required to run examples)
-|conf (containing configuration files)
-|corpus (containing the raw files being analysed, arranged in subfolders by project)
-|analysis (containing syntax-analysed files)
-|logs (containing log files)
</pre>

Before starting, you'll want to generate a jdbc-terms.properties file, and place it in the <tt>conf</tt> directory.

The <tt>jdbc-terms.properties</tt> file should look something like this:
<pre>
jdbc.driverClassName=org.postgresql.Driver
jdbc.url=jdbc:postgresql://localhost:5432/terms?charSet=UTF-8
jdbc.username=nlp
jdbc.password=nlp
</pre>

Obviously, the username, password, and database name should be changed if you selected different names when installing the database.

<h2>Syntax analysis</h2>

The first step in terminology extraction is syntax analysis. During this step, Talismane analyses the syntax of a raw text file, and stores its syntax analysis results in another file, using the CoNLL-X format.

First, make sure you have prepared a text file out of which you want to extract terminology (Talismane can currently only analyse raw text files).

Place a file you want to analyse in a subdirectory of the <tt>corpus</tt> directory, and open a command console, navigate to the Talismane directory, and run the following command.

<pre>
java -Xmx1G -jar -Dconfig.file=conf/talismane-fr-[VERSION].conf talismane-core-[VERSION]-shaded.jar --analyse --sessionId=fr --encoding=UTF8 --inFile=c:/data/input/frTest.txt --outFile=c:/data/output/frTest.tal --builtInTemplate=with_location --logConfigFile=examples/conf/logback.xml
</pre>

Options:
<ul>
<li>builtInTemplate=with_location: this is required for terminology extraction to work</li>
<li>inputEncoding: select the input encoding of your source text file. In the above command, it is in the default windows ANSI encoding (Cp1252).</li>
<li>outputEncoding: it is best to select UTF8 here</li>
</ul>

In order to ensure that progress is being made, you can look at the log files generated in the <tt>logs</tt> directory, or else you can look at the syntax analysis file generated in the path indicated by the <tt>outFile</tt> parameter above. Make sure you open these files with an editor which does not lock the files, such as Notepad++.

<h2>Terminology extraction</h2>

Once syntax analysis is complete, you can procede to terminology extraction. During this step, Talismane analyses the syntax analysis file, and extracts term candidates, currently defined as contiguous noun phrases. These terms are stored in the database created above.

The command for terminology extraction is as follows.

<pre>
java -Xmx1G -Dconfig.file=talismane-fr-X.X.X.conf -jar talismane-term-extractor-X.X.X.jar command=extract inFile=analysis/project1/termTest.tal encoding=UTF8 databaseProperties=conf/jdbc-terms.properties depth=3 projectCode=termTest1
</pre>

Options:
<ul>
<li>inFile: taken as the outFile argument of the previous command</li>
<li>encoding: use the outputEncoding defined in the previous command</li>
<li>databaseProperties: the database properties file generated as per above</li>
<li>depth: the maximum term depth to extract. Depth=1 means only the noun itself is extracted. Depth=2 means the noun is extracted with any modifiers (adjectives) and dependent prepositional phrases, stopping at the object of the prepositional phrase. Depth=3 will include modifiers of this object, etc. Coordination does not add to the depth.</li>
<li>projectCode: an arbitrary project code used to identify this project downstream.</li>
</ul>

<h2>Terminology viewing and selection</h2>

Finally, you can view and select term candidates using the following command:

<pre>
java -Xmx500M -jar talismane-term-viewer-X.X.Xb.jar
</pre>

When the window opens, the first thing you want to do is go to Settings→Preferences.

You need to enter the following items:
<ul>
<li>Databse URL/username/password: Enter the database URL, username and password already entered in the <tt>jdbc-terms.properties</tt> file above.</li>
<li>Database Project Code: Enter the project code chosen during terminology extraction</li>
<li>CSV Separator: Enter the CSV separator used by your system (comma for English operating systems, semicolon for French).</li>
<li>Editor: optionally, enter the path to a text editor used to open files in the corpus. Example: <tt>C:\Program Files\Notepad++\notepad++.exe</tt></li>
<li>Arguments: optionally, arguments used to tell the editor which filename, line and column to navigate to. Example for Notepad++:<tt> -n%line -c%column %file</tt></li>
</ul>

Make sure you push the OK button.

Then, go to File→Open Database...

At this point, the terms you extracted should appear. If none appear, lower the minimum frequency, and reload.

You can now navigate among terms, mark terms that interest you, show only marked terms, and then export them for usage in another software package.


