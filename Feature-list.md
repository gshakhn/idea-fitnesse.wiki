Welcome to the IDEA-FitNesse wiki!

This plugin adds FitNesse/SLiM support to IntelliJ.

Here's a small "Plan de Campagne".

IDE navigation/references:

 - [x] Syntax highlighting
 - [x] Relative (sibling) wiki references
 - [x] Support Decision table:
    - [x] go to fixture class
    - [x] go to fixture setter method
    - [x] go to fixture getter method
    - [x] find usages for all the above (QueryExecutor?)
    - [x] Annotate when methods can not be found (Annotator?)
    - [x] comment columns
 - [x] Support Script table
    - [x] go to script fixture class
    - [x] go to fixture method
    - [x] do method lookup for tables without fixture class
 - [x] Support Query table and derivatives
    - [x] go to fixture class
    - [x] go to fixture method
 - [x] Support Scenario table
    - [x] go to fixture method (method lookup)
    - [x] find scenario table from script table
    - [x] find scenario table from decision table
 - [x] Support Table table
    - [x] go to fixture class
 - [x] Support Dynamic decision table
    - [x] go to fixture class
    - [ ] <del>go to fixture method</del>
 - [x] go to fixture class with fully qualified name

Execution:

 - [x] Add execute test action
   - [x] define FitNesse root?
 - [x] Add debug support for test page execution (only the essentials)
 - [x] Execute test suites
 - [x] Human readable console output (preferably with color)
 
 - [x] Port features from https://bitbucket.org/mmeiboom/fitnesse-plugin-for-intellij
   - [x] Comment provider
   - [x] Bold and italic styling
   - [x] Folding
   - [x] Tables should be recognised in collapsible sections

 - [x] Relative (sibling) wiki references
 - [x] Create page, with content.txt/properties.xml
 - [x] Hide backup zip files from FitNesse tree

Improve execution:
 - [x] support run/debug from project menu
 - [x] support run/debug from run tree (console?)
 - [x] Highlighted tables in run/debug output


 - [x] Release 1.0 if everything above this line works

--------------

Basic auto-complete:
 - [x] for fixture classes basic
 - [x] for Decision tables (fixture classes + scenario's)
 - [x] for method names
 - [x] for method names and scenario names in script rows
 - [x] for method names and scenario argument for decision tables

Formatter:

 - [x] Better formatting (wiki like) for test results
 - [x] Formatting for simple table
 - [x] Fix formatting for format `| script: echo fixture |`
 - [x] Fix formatting for format `!| script | echo fixture |`
 - [x] Fix formatting for scenario table names
 - [x] Fix formatting for escaped tables
 - [x] Fix empty cells

Content assist:
 - [x] create classes based on fixture class name
 - [x] Add method based on fixture
 - [x] Syntax checking: warning for missing references
 - [x] Find usages from Java to wiki page (via FixtureClassIndex and FixtureMethodIndex)
 - [x] Do not display Java fixture classes as unused, when only used by FitNesse
 - [ ] rename:
    - [x] fixture names / classes
    - [ ] fixture names with fully qualified class names defined
    - [x] decision table methods (by renaming Java method)
    - [x] script table methods (by renaming Java method)
    - [ ] scenario names
       - [ ] scenario used in decision table name
       - [ ] scenario used in script row

Navigation:

 - [ ] resolve wiki links with parent, child and absolute paths
 - [ ] Resolve Anchor links
 - [ ] Find usages for scenario tables

Make fixture resolution more FitNesse-like:

 - [ ] Import table support
 - [ ] Library table support
    - [ ] go to fixture class
 - [ ] Support included files when looking up imports, libraries, scenario's
 - [ ] auto-include (Suite)SetUp/TearDown
 - [ ] auto-include scenario libraries

Page creation:

 - [ ] create a single file page format (move properties in page header? Markdown support?)
 - [ ] Mark FitNesseRoot directory? (see com.jetbrains.python.module.PyContentEntriesEditor (Template Folder))

More:

 - [ ] Make Java specific part (reference resolution) optional, so plugin also works with PyCharm, PhpStorm, etc.
 - [x] Display page name in editor tab, instead of `content.txt`
 - [ ] Add properties tab/section to editor window.
 - [x] Code formatting (Cmd-Alt-L) (check Cucumber's GherkinFormattingModelBuilder) See https://github.com/gshakhn/idea-fitnesse/issues/12
 - [x] Support IntelliJ 15
 - [ ] Symbol highlighting (highlight snippets starting with an exclamation mark)
 - [ ] Deal with symlinks?
 - [ ] create structure view factory for wiki pages
 - [ ] Launch a wiki server