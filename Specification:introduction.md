This chapter defines the meaning of this specification document.

== Background ==
Several people at ESEO’s developed separate tools to different perform EMC experiments, be it immunity, radiation, near-field or conducted. These tools served their respective purposes and were incrementally adapted with the changing needs. As the software was never really refactored, it became more and more difficult to maintain. Also, generic functionalities (immunity criteria, for example) could not easily be shared between different programs.

Thus grew the dream of an EMC measurement tool, that unites the measurement functionalities that were already implemented, but in an extendable manner. Furthermore, this major rework can be used to improve the general behavior of the experiment software (starting and stopping of experiments, saving and visualizing results, documentation of experiments, for example).

Lacking a better name, the project currently bears the name ‘EMC Testbench’.

== Purpose ==
To realize the above mentioned dream, we will need a team effort. It is not necessary to entirely imagine the end result before writing the first line of code, but there are some fundamental choices that need to be taken first (language, development environment, development discipline, planning, for example).

We are a team of engineers, which means that we quickly have ideas about how the dream should be realized, eager to begin. Therefore, engineers often discuss (with religious zeal) about how, while actually, they do not agree about what they want to realize.

The purpose of this specification document is to agree upon what we want and when, before discussing how. As a result, this document shall contain no mention about how the software should be developed, but only about what the end result should look like, what it should do, and when we probably need what functionality.
Objectivity

To facilitate the discussion about how, we will try to make this specification objective and concrete. For example, when speaking about deployability, we could specify:
<blockquote>It shall be easy to deploy the software,</blockquote>
Which is good, but some may consider manually including dependencies easy, while others will want to only have to copy a self-contained *.exe. Especially because distributions may not be needed all the time, this may be a point of debate. The result of this debate could be:
<blockquote>At any given time, creating a distribution from the development environment should take no longer than 15 minutes of programmer intervention,</blockquote>
Which is a specification that will be validated equally by any person. The numbers (15 minutes) are no hard pass/fail criteria, but give an idea of the order of magnitude.

== Definitions ==

This documentation shall be written in US English.

The specification shall be written using the wordings standardized in RFC 2119, which are repeated essentially below.

{|
!|must
|This word, or the terms required or shall, mean that the definition is an absolute requirement of the specification.
|-
!|must not
|This phrase, or the phrase shall not, mean that the definition is an absolute prohibition of the specification.
|-
!|should
|This word, or the adjective recommended, mean that there may exist valid reasons in particular circumstances to ignore a particular item, but the full implications must be understood and carefully weighed before choosing a different course.
|-
!|should not
|This phrase, or the phrase not recommended mean that there may exist valid reasons in particular circumstances when the particular behavior is acceptable or even useful, but the full implications should be understood and the case carefully weighed before implementing any behavior described with this label.
|-
!|may
|This word, or the adjective optional, mean that an item is truly optional.
|-
|}
These wordings, however, do not imply when a certain specification shall be met. The [https://github.com/eseo-emc/emctestbench/issues/milestones?direction=asc&sort=due_date milestones on this site] will define when what (group of) specification(s) shall be met.

Further terminology:
{|
!|experiment
|Measurements taken while applying factors.
|-
!|measurement
|Careful observation.
|-
!|factor
|Controlled quantity that is believed to influence measurement results.
|-
!|test
|Software verification.
|-
|}
