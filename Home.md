The Talismane Terminology Extractor is currently only available for French.
Efforts are underway to make it more generic so it can apply to any language.

Before beginning, make sure you follow the [Talismane installation instructions](https://github.com/urieli/talismane/wiki/Setup).

<h2>Prerequisites</h2>

<ul>
<li>PostgreSQL 9.0+: <a href="http://www.postgresql.org/download/">http://www.postgresql.org/download/</a></li>
<li>Java 1.8+: <a href="https://java.com/en/download/">https://java.com/en/download/</a></li>
<li>Notepad++ (optional but recommended on Windows): <a href="http://notepad-plus-plus.org/">http://notepad-plus-plus.org/</a></li>
</ul>

Once PostgreSQL is installed, you need to download the database schema at:
https://raw.githubusercontent.com/urieli/talismane-terminology/master/talismane_term_extractor/sql/terms_schema.sql

Next, to create the terms database:

<ol>
<li>Open the command line console</li>
<li>Navigate to the folder containing terms_schema.sql, e.g. <tt>cd c:\talismane\</tt>. If you don't navigate to this folder (on Windows), you're likely to get permissions problems.
<li>Type <tt>psql postgres postgres</tt></li>
<li>Enter the command: <tt>CREATE USER nlp PASSWORD 'nlp';</tt> (you may choose a better password of course)</li>
<li>Enter the command: <tt>CREATE DATABASE terms OWNER=nlp TEMPLATE=template0 ENCODING='UTF8';</tt></li>
<li>Enter the command: <tt>\connect terms nlp</tt></li>
<li>Enter the command: <tt>\i terms_schema.sql</tt>
</ol>

You are now ready to begin extracting terms.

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
java -Xmx1G -Dconfig.file=talismane-fr-X.X.X.conf -jar talismane-core-X.X.X.jar inFile=corpus/project1/termTest.txt outFile=analysis/project1/termTest.tal builtInTemplate=with_location inputEncoding=Cp1252 outputEncoding=UTF8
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


