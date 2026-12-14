---
title: When Python Counts Two, Tamil Sees Something Else
author: Rakshitha
date: 2026-12-14
category: Engineering
excerpt: A simple Python slice reveals a surprising challenge in handling Tamil text and building multilingual applications.
authorlink: https://github.com/rakshithap2025cse-ctrl
---

# When Python Counts Two, Tamil Sees Something Else

*How a simple string slice can break a word in a multilingual application.*

Take the Tamil word **நன்றி**, which means "thank you".

If I asked you to take its first two letters, you would probably say **நன்**.

Now let's ask Python to do the same thing. Using the expression `நன்றி[:2]` on the string produces **நன**.

Something is missing. The pulli (்) has disappeared, changing how the word is read.

At first, this looks like a small Python mistake. But Python hasn't made a mistake at all. It has simply counted something different from what we see as a character.

And that raises an interesting question: **When we say "two characters", what exactly are we counting?**

## Python wasn't wrong. It was counting differently.

In Python, strings are sequences of Unicode code points.

A Unicode code point is a number assigned to a character or symbol in the Unicode standard. Python uses these code points when performing operations such as indexing and slicing.

For English text, this distinction often goes unnoticed. Taking the first two characters of "Hello" gives "He", exactly what we expect.

But scripts such as Tamil use combinations of base letters and vowel signs. Splitting those combinations at the wrong place can change how the text appears or is read.

To understand why, we need to look at three different ways of counting text.

## Three ways to look at one word

Consider the word **நன்றி**.

It can be represented in three ways:

- **Unicode code points:** ந, ன, ், ற, ி — 5 code points.
- **Grapheme clusters:** ந, ன், றி — 3 grapheme clusters.
- **UTF-8 bytes:** 15 bytes.

These are not three different versions of the word. They are three different ways of representing and measuring it.

A code point is an individual Unicode value.

A grapheme cluster is a sequence of one or more code points that a text-segmentation algorithm treats as a single user-perceived character.

A UTF-8 byte is part of the way text is stored or transmitted. Tamil characters can take multiple bytes, so byte count is not the same as character count.

This explains the original result. Python's slicing takes two code points, but what we want is the first two grapheme clusters.

## Let's try a few Tamil words

Instead of relying only on definitions, let's compare what ordinary Python slicing gives us with grapheme-aware segmentation.

For this experiment, I used ICU (International Components for Unicode), a library that provides text-boundary analysis.

The results are interesting:

- **நன்றி:** Python gives நன; the first two grapheme clusters give நன்.
- **தமிழ்:** Python gives தம; the first two grapheme clusters give தமி.
- **வணக்கம்:** Both methods give வண.
- **ஸ்ரீ:** Both give ஸ்ரீ when taking the first two grapheme clusters.

Notice something: not every word breaks.

For வணக்கம், both methods give the same result. But for நன்றி and தமிழ், ordinary slicing separates code points that belong together in a grapheme cluster.

That is why testing only one example can be misleading. A piece of code may appear to work for several inputs and still produce unexpected results for others.

## The problem doesn't stop at slicing

There is another Unicode detail worth knowing: two strings can look identical but have different internal representations.

Consider **கொ**.

It can be represented using a base letter followed by a combined vowel sign, or using the base letter followed by two separate vowel-sign code points.

In Python, these two representations can look the same but compare as unequal.

This is where **Unicode normalization** becomes useful.

NFC normalization converts canonically equivalent sequences into a consistent representation where possible. After applying NFC normalization to the two representations of கொ, they compare as equal.

This matters when comparing strings, searching text or checking for duplicates.

But there is an important distinction: **normalization does not make Python slicing grapheme-aware.**

Even after normalization, slicing நன்றி to its first two code points still produces நன. We need to handle text segmentation separately.

## Imagine this happening in a messaging app

Suppose someone sends the message:

**நன்றி நண்பா**

A messaging application wants to display a short preview containing only the first two visible characters.

Using ordinary Python slicing, the preview becomes **நன…**.

Using grapheme-aware segmentation, it can preserve the first two clusters and display **நன்…** instead.

The difference is small in code, but important in the way the text is presented.

The same idea applies to message previews, text truncation, search interfaces and character counters.

A safer approach is to:

- Normalize text when a consistent representation is needed.
- Segment it into grapheme clusters using a suitable Unicode library.
- Slice the resulting clusters instead of slicing the original string directly.
- Remember that a grapheme limit, a UTF-8 byte limit and a screen-width limit are three different things.

## Even grapheme clusters have limitations

There is one more detail: grapheme clusters are useful, but they are not a perfect replacement for every language-specific writing rule.

For example, ICU 74 segments **ஸ்ரீ** into two grapheme clusters: **ஸ்** and **ரீ**.

Some readers may consider the entire sequence a single orthographic unit.

This shows that grapheme segmentation follows Unicode text-boundary rules. Those rules are designed to approximate user-perceived characters, but they do not always capture every language's writing conventions.

For Tamil and other scripts, additional language-specific rules may sometimes be needed depending on the application.

## So, what did this little experiment teach us?

The original Python expression was only a small slice of a string. But understanding its output required looking at Unicode, code points, grapheme clusters, normalization and text segmentation.

The important lesson isn't that Python slicing is bad. It is that **we need to choose the right way to count text for the job we're doing.**

When building multilingual applications, something as ordinary as cutting a string can affect how a word is displayed.

Python counted two. Tamil needed two complete grapheme clusters.

And sometimes, understanding that difference is what makes an application feel like it was actually built for everyone.

## References

- [Unicode Standard Annex #29 – Unicode Text Segmentation](https://www.unicode.org/reports/tr29/)
- [Unicode Standard Annex #15 – Unicode Normalization Forms](https://www.unicode.org/reports/tr15/)
- [ICU Documentation – Boundary Analysis](https://unicode-org.github.io/icu/userguide/boundaryanalysis/)
- [Python Documentation – unicodedata](https://docs.python.org/3/library/unicodedata.html)
- [RFC 3629 – UTF-8](https://www.rfc-editor.org/rfc/rfc3629)
- [W3C Tamil Layout Requirements – 2020 Working Draft](https://www.w3.org/TR/2020/WD-tamil-layout-20200916/)

*Experiment note: The reported ICU results use Python 3.12.3 and ICU 74. Segmentation results can vary with Unicode and ICU versions.*
