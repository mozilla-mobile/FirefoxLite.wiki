## Overview
Welcome to Firefox Rocket development! We are happy to have you with us. This guide gives you the idea of our development guideline like naming convention, cooperation workflow etc. If not listed, just align standard Java/Android conventions (lint should handle most of the cases). Below document is for Java code.


## Naming Conventions
* Class variable: Start from lower case and no prefix (e.g. m/s)
* UI Test class: Use the same package structure as main source set as possible. 
* UI Test method: <testStepsWithCarmelCase_expectedResult>

## Other Conventions
* Add final as much as possible.
* Add @VisibleForTesting for code in the none-testing source set
* Add @CheckForResult on methods if the result is important to check/handle
* Commit message(TBD): <component name>: Description of this commit. Fix #<issue number>. e.g. add2home: Update pin shortcut icon. Fix issue#1622.

## Cooperation workflow
(TBD)

## Component List
(TBD)

## Reviewer
(TBD)

## Communication Channel
(TBD)

