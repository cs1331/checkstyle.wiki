# CS 1331 Checkstyle Wiki

This Wiki provides information about the checkstyle project maintained by the
instructional staff of Computer Science 1331 at Georgia Institute of
Technology. For the course, students are required to conform to style
guidelines in homework submissions, and are docked points for violations
reported by checkstyle.

The course version of the checkstyle tool has been changed from the main branch
of open-source development mostly to streamline distribution to students, many
of whom may be learning to use the command line for the first time. Checkstyle
is usually distributed with at least two files: an executable `.jar` alongside
an `.xml` configuration file. For this project we bundle the latter
configuration into the `.jar` file, so that students have only one file to keep
track of (and a shorter command to type).

The specific configuration bundled into our distribution is, necessarily, a
part of this project. Future changes to these configurations (including adding
or removing checks) should be made to either the [base checkstyle checks][] or
the [javadoc-specific checkstyle checks][]. These two configuration files are
separated mainly to support the usual course policy of adopting javadoc
conventions slightly later than the main body of checkstyle checks.
[base checkstyle checks]: <../blob/master/src/main/resources/cs1331_javadoc.xml>
[javadoc-specific checkstyle checks]: <../blob/master/src/main/resources/cs1331_javadoc.xml>
