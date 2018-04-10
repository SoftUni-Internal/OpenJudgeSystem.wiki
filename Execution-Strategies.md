# What is an Execution Strategy?
Execution strategy in the context of Judge is a class that manages the way a submitted user code will be processed. Depending of the submission type, it sets the execution path a submission will follow, until it returns an execution result, from which the points will be calculated. For every different submission type, from simple block of C#, Java, JavaScript or other language code, to entire solution, database query or plain HTML and CSS, different execution strategy will be in charge of the way a submission is handled by the system.

## How it works?
When a lecturer or admin creates a Problem he has to add a bunch of information for the specific problem, which information will be later used to create the "Execution context". The execution context contains information like the tests(input data, expected output, unit tests), memory limit, time limit, the submission type etc. When a user submits it's code or file, depending of the Submission Type, an Execution strategy of type `IExecutionStrategy` will be created and the submission will be handled by the concrete implementation of this interface by executing the user code under some restrictions and comparing the result to the tests or running the tests against this result, taking in concern the limitations provided from the Execution Context.

# Execution Strategies in Open Judge System and their role

***
### Strategies that compile the user code, give input and check the output against a predefined values.
* `CompileExecuteAndCheckExecutionStrategy` **C# code**, **C# project/solution** | _compiled by:_ [MSBuild](https://msdn.microsoft.com/en-us/library/dd393574.aspx), _executed by:_ [MSBuild](https://msdn.microsoft.com/en-us/library/dd393574.aspx)
* `DotNetCoreCompileExecuteAndCheckExecutionStrategy` **C# .NET Core code** | _compiled by:_ [dotnet CLI](https://docs.microsoft.com/en-us/dotnet/core/tools/?tabs=netcore2x), _executed by:_ [dotnet CLI](https://docs.microsoft.com/en-us/dotnet/core/tools/?tabs=netcore2x)
* `DotNetCoreProjectExecutionStrategy` **.NET Core Project** | _compiled by:_ [dotnet CLI](https://docs.microsoft.com/en-us/dotnet/core/tools/?tabs=netcore2x), _executed by:_ [dotnet CLI](https://docs.microsoft.com/en-us/dotnet/core/tools/?tabs=netcore2x)
* `CPlusPlusCompileExecuteAndCheckExecutionStrategy` **C++ code** | _compiled by:_ [g++](https://courses.cs.washington.edu/courses/cse326/00wi/unix/g++.html), _executed by:_ [g++](https://courses.cs.washington.edu/courses/cse326/00wi/unix/g++.html)
* `CPlusPlusZipFileExecutionStrategy` **C++ Zip File** | _compiled by:_ [g++](https://courses.cs.washington.edu/courses/cse326/00wi/unix/g++.html), _executed by:_ [g++](https://courses.cs.washington.edu/courses/cse326/00wi/unix/g++.html)
* `JavaPreprocessCompileExecuteAndCheck` **Java code** | _compiled by:_ [javac](https://docs.oracle.com/javase/7/docs/technotes/tools/windows/javac.html), _executed by:_ [java.exe](https://java.com/en/download/whatis_java.jsp)
* `JavaZipFileCompileExecuteAndCheck` **Java zip file** | _compiled by:_ [javac](https://docs.oracle.com/javase/7/docs/technotes/tools/windows/javac.html), _executed by:_ [java.exe](https://java.com/en/download/whatis_java.jsp)
* `NodeJsPreprocessExecuteAndCheck` **JavaScript code (NodeJS)** | _compiled by:_ , _executed by:_ [Node.js](https://nodejs.org/en/)
... <details><summary>Dependencies</summary>
  * [Underscore.js](http://underscorejs.org/)
</details>

* `PythonExecuteAndCheck` **Python code** | _compiled by:_ , _executed by:_ [Python.exe](https://www.python.org/)
* `PhpCliExecuteAndCheck` **PHP code (CLI)** |  _compiled by:_ , _executed by:_ [PHP CLI](http://php.net/manual/bg/features.commandline.php)
* `PhpCgiExecuteAndCheck` **PHP code (CGI)** | _compiled by_: , _executed by_: [PHP CGI](http://php.net/manual/bg/install.unix.commandline.php)
* `PhpProjectExecutionStrategy` **PHP Project** | _compiled by:_ , _executed by:_ [PHP CLI](http://php.net/manual/bg/features.commandline.php)
* `RubyExecutionStrategy` **Ruby Code** | _compiled by:_ , _executed by:_ [Ruby.exe](https://www.ruby-lang.org/en/)

### Strategies that execute predefined Unit tests against a submitted block of code.
* `NodeJsPreprocessExecuteAndRunJsDomUnitTests` **JavaScript code (DOM unit tests)** | _compiled by:_ , _executed by:_ [Node.js](https://nodejs.org/en/)
... <details><summary>Dependencies</summary>
  * [Underscore.js](http://underscorejs.org/)
  * [Mocha](https://www.npmjs.com/package/mocha)
  * [Sinon](https://www.npmjs.com/package/sinon)
  * [Chai](https://www.npmjs.com/package/chai)
  * [Sinon-Chai](https://www.npmjs.com/package/sinon-chai)
  * [jsdom](https://www.npmjs.com/package/jsdom)
  * [jQuery](https://www.npmjs.com/package/jquery)
</details>

* `NodeJsExecuteAndRunAsyncJsDomTestsWithReactExecutionStrategy` **JavaScript code (Async DOM unit tests with React)** | _compiled by:_ , _executed by:_ [Node.js](https://nodejs.org/en/)
... <details><summary>Dependencies</summary>
  * [Underscore.js](http://underscorejs.org/)
  * [Mocha](https://www.npmjs.com/package/mocha)
  * [Sinon](https://www.npmjs.com/package/sinon)
  * [Chai](https://www.npmjs.com/package/chai)
  * [Sinon-Chai](https://www.npmjs.com/package/sinon-chai)
  * [jsdom](https://www.npmjs.com/package/jsdom)
  * [Handlebars](https://www.npmjs.com/package/handlebars)
  * [Babel](https://www.npmjs.com/package/Babel)
  * [React](https://www.npmjs.com/package/react)
  * [React JSX plugin](https://www.npmjs.com/package/babel-plugin-transform-react-jsx)
  * [React-DOM](https://www.npmjs.com/package/@types/react-dom)
</details>

* `NodeJsPreprocessExecuteAndRunUnitTestsWithMocha` **JavaScript code (Mocha unit tests)** | _compiled by:_ , _executed by:_ [Node.js](https://nodejs.org/en/)
... <details><summary>Dependencies</summary>
  * [Underscore.js](http://underscorejs.org/)
  * [Mocha](https://www.npmjs.com/package/mocha)
  * [Sinon](https://www.npmjs.com/package/sinon)
  * [Chai](https://www.npmjs.com/package/chai)
  * [Sinon-Chai](https://www.npmjs.com/package/sinon-chai)
</details>

### Strategies that execute predefined Unit tests against a submitted binary solution.
* `CSharpProjectTestsExecutionStrategy` **C# Project Tests** |  _compiled by:_ [MSBuild](https://msdn.microsoft.com/en-us/library/dd393574.aspx), _executed by:_ [MSBuild](https://msdn.microsoft.com/en-us/library/dd393574.aspx)
* `CSharpAspProjectTestsExecutionStrategy` **C# ASP Project Tests** | _compiled by:_ [MSBuild](https://msdn.microsoft.com/en-us/library/dd393574.aspx), _executed by:_ [MSBuild](https://msdn.microsoft.com/en-us/library/dd393574.aspx)
* `CSharpPerformanceProjectTestsExecutionStrategy` **C# Performance Project Tests** | _compiled by:_ [MSBuild](https://msdn.microsoft.com/en-us/library/dd393574.aspx), _executed by:_ [MSBuild](https://msdn.microsoft.com/en-us/library/dd393574.aspx)
* `DotNetCoreProjectTestsExecutionStrategy` **.NET Core Project Tests** | _compiled by:_ [dotnet CLI](https://docs.microsoft.com/en-us/dotnet/core/tools/?tabs=netcore2x), _executed by:_ [dotnet CLI](https://docs.microsoft.com/en-us/dotnet/core/tools/?tabs=netcore2x) 
* `JavaProjectTestsExecutionStrategy` **Java Project Tests** | _compiled by:_ [javac](https://docs.oracle.com/javase/7/docs/technotes/tools/windows/javac.html), _executed by:_ [java.exe](https://java.com/en/download/whatis_java.jsp)
* `JavaSpringAndHibernateProjectExecutionStrategy` **Java Project (Spring + Hibernate)** | _compiled by:_ [Maven](https://maven.apache.org/guides/getting-started/windows-prerequisites.html), _executed by:_ [Maven](https://maven.apache.org/guides/getting-started/windows-prerequisites.html)
* `NodeJsZipPreprocessExecuteAndRunUnitTestsWithDomAndMocha` **JavaScript Zip File (DOM, Mocha and Module Transpiling)** | _compiled by:_ , _executed by:_ [Node.js](https://nodejs.org/en/)
... <details><summary>Dependencies</summary>
  * [Underscore.js](http://underscorejs.org/)
  * [Mocha](https://www.npmjs.com/package/mocha)
  * [Sinon](https://www.npmjs.com/package/sinon)
  * [Chai](https://www.npmjs.com/package/chai)
  * [Sinon-Chai](https://www.npmjs.com/package/sinon-chai)
  * [jsdom](https://www.npmjs.com/package/jsdom)
  * [Handlebars](https://www.npmjs.com/package/handlebars)
  * [jQuery](https://www.npmjs.com/package/jquery)
</details>

### Strategies that compile and execute unit tests from submitted binary solution against a predefined code
* `CSharpUnitTestsExecutionStrategy` **C# Unit Tests** | _compiled by:_ [NUnit-Console](http://nunit.org/docs/2.2/nunit-console.html), _tests executed by:_ [NUnit](http://nunit.org/)
* `JavaUnitTestsExecutionStrategy` **Java Unit Tests** | _compiled by:_ [javac](https://docs.oracle.com/javase/7/docs/technotes/tools/windows/javac.html), _tests executed by:_ [JUnit](http://junit.org/junit5/docs/current/user-guide/)
* `NodeJsPreprocessExecuteAndRunCodeAgainstUnitTestsWithMochaExecutionStrategy` **JavaScript code (Unit Tests with Sinon and Mocha)** _compiled by:_ , _tests executed by:_ [Sinon](http://sinonjs.org/), [Mocha](https://mochajs.org/)

### Other strategies
* `NodeJsZipExecuteHtmlAndCssStrategy` **HTML and CSS Zip File (DOM and Mocha)** | _compiled by:_ , _executed by:_ [Node.js](https://nodejs.org/en/)
* `DotNetCoreTestRunner` **.NET Core Test Runner** | _compiled by:_ [MSBuild](https://msdn.microsoft.com/en-us/library/dd393574.aspx), _executed by:_ [MSBuild](https://msdn.microsoft.com/en-us/library/dd393574.aspx)
* `PhpProjectWithDbExecutionStrategy` **PHP Project with DB** | _compiled by:_ , _executed by:_ [PHP CLI](http://php.net/manual/bg/features.commandline.php)

### SQL Strategies

#### SQL Strategies that prepare database from test input query, run a submitted query on this database and check result against a predefined output
* `SqlServerLocalDbPrepareDatabaseAndRunQueriesExecutionStrategy` **SQL Server prepare DB & run queries**
* `MySqlPrepareDatabaseAndRunQueriesExecutionStrategy` **MySQL prepare DB & run queries**

#### SQL Strategies that prepare database from submitted skeleton or query, run a predefined query on this database and check result against a predefined output
* `SqlServerLocalDbRunQueriesAndCheckDatabaseExecutionStrategy` **SQL Server run queries & check DB**
* `SqlServerLocalDbRunSkeletonRunQueriesAndCheckDatabaseExecutionStrategy` **SQL Server run skeleton, run queries & check DB**
* `MySqlRunQueriesAndCheckDatabaseExecutionStrategy` **MySQL run queries & check DB**
* `MySqlRunSkeletonRunQueriesAndCheckDatabaseExecutionStrategy` **MySQL run skeleton, run queries & check DB**