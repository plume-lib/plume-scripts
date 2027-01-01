.PHONY: test clean all

all: test

test: test-words test-reldir test-guessstrip test-javaexception test-incomparable \
  test-mixedpaths test-outsiderepo test-outsideandinside test-gitprefix test-gradleindent \
  test-quotedsource test-summary

# If a recipe fails, don't leave its output file, which would make the next run skip the recipe.
.DELETE_ON_ERROR:


# "words" test

test-words: words2-lint-pruned.txt-goal-nofilename words2-lint-pruned.txt-nofilename
	diff $^

# words1.txt and words2.txt are subsets of words.txt.
words1.txt: words.txt
	grep -v 'a.*e.*t' $< > $@

words2.txt: words.txt
	grep -v 'a.*a.*e' $< > $@

# Suppose that the edit goes from words1.txt to words2.txt.
words12.diff: words1.txt words2.txt
	diff -u $^ > $@ || true

words-lint.txt: words.txt
	grep -Hn 'a.*i' $< > $@ || true

# Suppose that there are warnings on files with "a.*i".
words2-lint.txt: words2.txt
	grep -Hn 'a.*i' $< > $@ || true

words2-lint-pruned.txt: ../../lint-diff.py words12.diff words2-lint.txt
	../../lint-diff.py --context=0 words12.diff words2-lint.txt > $@ || true

# The goal is lines from words-lint.txt that are in words2.txt but not words1.txt.
# The perl command removes lines that match both a.*e.*t and a.*a.*e .
words2-lint-pruned.txt-goal: words-lint.txt
	grep ':.*a.*e.*t' $< | perl -ni -e 'print unless /a.*e.*t/ && /a.*a.*e/' > $@ || true

%-nofilename: %
	sed 's/^[-A-Za-z0-9.]\{1,\}:[0-9]\{1,\}://' $< > $@


# "reldir" test

test-reldir: reldir-lint-pruned.txt-goal reldir-lint-pruned.txt
	diff $^

reldir-lint-pruned.txt: ../../lint-diff.py reldir.diff reldir-lint.txt
	../../lint-diff.py --strip-diff=1 --strip-lint=2 --context=0 reldir.diff reldir-lint.txt > $@ || true


# "guessstrip" test

test-guessstrip: guessstrip-lint-pruned.txt-goal guessstrip-lint-pruned.txt
	diff $^

guessstrip-lint-pruned.txt: ../../lint-diff.py guessstrip.diff guessstrip-lint.txt
	../../lint-diff.py --guess-strip guessstrip.diff guessstrip-lint.txt > $@ || true

# "javaexception" test

test-javaexception: javaexception-lint-pruned.txt-goal javaexception-lint-pruned.txt
	diff $^

javaexception-lint-pruned.txt: ../../lint-diff.py javaexception.diff javaexception-lint.txt
	../../lint-diff.py --guess-strip javaexception.diff javaexception-lint.txt > $@ || true


# "incomparable" test

# The lint tool reports some paths relative to a module and others relative to
# the repository, so the candidate strip values are not pointwise comparable.
test-incomparable: incomparable-lint-pruned.txt-goal incomparable-lint-pruned.txt
	diff $^

incomparable-lint-pruned.txt: incomparable.diff incomparable-lint.txt ../../lint-diff.py
	../../lint-diff.py --guess-strip --context=0 incomparable.diff incomparable-lint.txt > $@ || true


# "mixedpaths" test

# The lint output contains both relative paths and absolute paths, as when it
# holds the output of two tools, so no one pair of strip values suits them all.
test-mixedpaths: mixedpaths-lint-pruned.txt-goal mixedpaths-lint-pruned.txt
	diff $^

mixedpaths-lint-pruned.txt: mixedpaths.diff mixedpaths-lint.txt ../../lint-diff.py
	../../lint-diff.py --guess-strip --context=0 mixedpaths.diff mixedpaths-lint.txt > $@ || true


# "outsiderepo" test

# An absolute path is outside the repository but has the same basename as a
# changed file.  No warning is about a changed line.
test-outsiderepo: outsiderepo-lint-pruned.txt-goal outsiderepo-lint-pruned.txt
	diff $^

# There is no `|| true` because lint-diff.py should succeed.  Since the goal file is
# empty, `|| true` would make this test pass even if lint-diff.py crashed.
outsiderepo-lint-pruned.txt: mixedpaths.diff outsiderepo-lint.txt ../../lint-diff.py
	../../lint-diff.py --guess-strip --context=0 mixedpaths.diff outsiderepo-lint.txt > $@


# "outsideandinside" test

# Like the "outsiderepo" test, but another absolute path, which has more
# directories, is inside the repository.
test-outsideandinside: outsideandinside-lint-pruned.txt-goal outsideandinside-lint-pruned.txt
	diff $^

outsideandinside-lint-pruned.txt: mixedpaths.diff outsideandinside-lint.txt ../../lint-diff.py
	../../lint-diff.py --guess-strip --context=0 mixedpaths.diff outsideandinside-lint.txt > $@ || true


# "gitprefix" test

# A relative path contains a directory (say, a symbolic link to the repository)
# named "b", which matches the "b/" prefix that git adds to file names in a diff.
# The absolute path does not contain "b".
test-gitprefix: gitprefix-lint-pruned.txt-goal gitprefix-lint-pruned.txt
	diff $^

gitprefix-lint-pruned.txt: mixedpaths.diff gitprefix-lint.txt ../../lint-diff.py
	../../lint-diff.py --guess-strip --context=0 mixedpaths.diff gitprefix-lint.txt > $@ || true


# "gradleindent" test

# After Gradle outputs all warnings, it prints "> Compilation failed; see the
# compiler output below." and then prints warnings, indented by two spaces.
# A warning there can repeat a warning that Gradle printed earlier.
test-gradleindent: gradleindent-lint-pruned.txt-goal gradleindent-lint-pruned.txt
	diff $^

gradleindent-lint-pruned.txt: gradleindent.diff gradleindent-lint.txt ../../lint-diff.py
	../../lint-diff.py --context=0 gradleindent.diff gradleindent-lint.txt > $@ || true


# "quotedsource" test

# A continuation line that quotes source code containing "name:digits:" is a
# continuation line, not a warning about a file whose name is the text that
# precedes the line number.
test-quotedsource: quotedsource-lint-pruned.txt-goal quotedsource-lint-pruned.txt
	diff $^

quotedsource-lint-pruned.txt: quotedsource.diff quotedsource-lint.txt ../../lint-diff.py
	../../lint-diff.py --context=0 quotedsource.diff quotedsource-lint.txt > $@ || true


# "summary" test

# After the warnings about changed lines, lint-diff.py prints to standard error how
# many it output, counting a repeated warning once.  It prints nothing there if it
# outputs only a Java exception.
test-summary: summary-stderr.txt-goal summary-stderr.txt
	diff $^

summary-stderr.txt: gradleindent.diff gradleindent-lint.txt guessstrip.diff guessstrip-lint.txt \
  javaexception.diff javaexception-lint.txt ../../lint-diff.py
	(../../lint-diff.py --context=0 gradleindent.diff gradleindent-lint.txt 2>&1 > /dev/null || true) > $@
	(../../lint-diff.py --guess-strip guessstrip.diff guessstrip-lint.txt 2>&1 > /dev/null || true) >> $@
	(../../lint-diff.py --guess-strip javaexception.diff javaexception-lint.txt 2>&1 > /dev/null || true) >> $@


# Miscellaneous targets

# The `clean` target would be simpler if all generated files were put in a subdirectory.
clean:
	rm -f words1.txt words2.txt words12.diff words-lint.txt words2-lint.txt words2-lint-pruned.txt words2-lint-pruned.txt-goal words2-lint.txt-goal-pruned words2-lint.txt-pruned words2-lint-pruned.txt-goal-nofilename words2-lint-pruned.txt-nofilename reldir-lint-pruned.txt guessstrip-lint-pruned.txt javaexception-lint-pruned.txt incomparable-lint-pruned.txt mixedpaths-lint-pruned.txt outsiderepo-lint-pruned.txt outsideandinside-lint-pruned.txt gitprefix-lint-pruned.txt gradleindent-lint-pruned.txt quotedsource-lint-pruned.txt summary-stderr.txt
