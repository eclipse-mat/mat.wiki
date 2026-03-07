Welcome to the Eclipse Memory Analyzer Toolkit wiki!

# About

The Eclipse Memory Analyzer tool (MAT) is a fast and feature-rich heap dump
analyzer that helps you find memory leaks and analyze high memory consumption
issues.

With Memory Analyzer one can easily

- find the biggest objects, as MAT provides reasonable accumulated size
(retained size)

- explore the object graph, both inbound and outbound references

- compute paths from the garbage collector roots to interesting objects

- find memory waste, redundant String objects, empty collection objects, etc

# Getting Started

## Installation

See the [download page](https://eclipse.org/mat/downloads.php) for installation
instructions.

## Basic Tutorials

Both the [Basic Tutorial chapter in the MAT documentation](https://help.eclipse.org/latest/index.jsp?topic=%2Forg.eclipse.mat.ui.help%2Fgettingstarted%2Fbasictutorial.html)
and the [Eclipse Memory Analyzer Tutorial by Lars Vogel](https://www.vogella.com/tutorials/EclipseMemoryAnalyzer/article.html)
are a good first reading, if you are just starting with MAT.

## Further Reading

Check:

- [Learning materials](learning_material.md). You will find there a
collection of presentations and web articles on Memory Analyzer, which are also
a good resource for learning.

- [Querying Heap Objects (OQL)](https://help.eclipse.org/topic/org.eclipse.mat.ui.help/tasks/queryingheapobjects.html)
- [OQL Advanced Reference](OQL.md)

# Getting a heap dump

Proceed over to [Getting a heapdump](getting_a_heapdump.md).

# Headless and Programmatic Usage

Memory Analyzer can be used without the desktop GUI. There are several
approaches depending on your needs:

- **ParseHeapDump scripts** -- run batch reports from the command line or in CI
  pipelines
- **Eclipse JIFA** -- a web application that wraps the MAT engine, providing a
  REST API and collaborative browser-based analysis
- **Direct OSGi embedding** -- bootstrap the Eclipse Equinox runtime to get full
  `ISnapshot` API access in your own JVM process
- **Docker** -- run MAT analysis in containers for portable CI/CD

See [Headless and Programmatic Usage](headless_and_programmatic.md) for details
on each approach.

# Dealing with large heaps

See some tips in [Large Heap Performance](large_heap_performance.md).

# Extending Memory Analyzer

Memory Analyzer is extensible, so new queries and dump formats can be added.
Please see the `dev-doc/` folder in the project repo for details.

# Related projects

- [MAT Calcite](https://github.com/vlsi/mat-calcite-plugin) is a plugin to allow
SQL queries against the heapdump.

- [Eclipse JIFA](https://eclipse-jifa.github.io/jifa/) wraps the MAT analysis
engine in a web application with a REST API. It handles the OSGi bootstrapping
internally, making it the simplest way to use the MAT engine from a non-Eclipse
Java application. JIFA also provides GC log, thread dump, and JFR analysis.
