
```mermaid
graph LR
   
    verify --> analyzeDecisionGaps
    verify --> listRuleStatements
    verify --> viewStatistics
    verify --> compressRules
    verify --> checkForConsistency
    verify --> checkForConstraintViolations
    verify --> checkCompleteness
    verify --> suggestTestData
    verify --> buildAionTestApp
    verify --> refactorDecision
    verify --> runSelfTests
    checkCompleteness --> generateCombinations
    checkCompleteness --> eliminateCoveredCombinations --> covers --> containsAtLeastOne --> decomposeCondition
    containsAtLeastOne --> determineDataType
     containsAtLeastOne --> isMoreGeneralPart
    analyzeDecisionGaps --> generateGapAnalysis --> findGaps 
    findGaps --> findGapsBetweenPairsOfStringConditionParts --> findGapBetweenTwoParts --> somethingOverlaps
    findGaps --> findGapsBetweenPairsOfContinuousConditionParts
    findGaps --> findGapsAroundOneContinuousConditionPart  --> findGapsAroundOnePart --> decomposeRange
    findGaps --> useOTHERforStringGaps
    findGaps --> useNOTforStringGaps
 
    findGapBetweenTwoParts --> decomposeRange
    findGaps --> findGapsAroundOneStringPart --> findGapsAroundOnePart
    compressRules --> mergeUsingSubsumption		
	compressRules --> mergeUsingCombination	
    subsumes --> IsMoreGeneralCondition
    mergeUsingSubsumption --> subsumes
    mergeUsingSubsumption --> outputsAreIdentical
    
    IsMoreGeneralCondition --> isMoreGeneralPart
    mergeUsingCombination --> outputsAreIdentical

    mergeUsingCombination --> rulesDifferByOneCondition
    mergeUsingCombination --> sameInputAttributes
    sameInputAttributes --> difference
    rulesDifferByOneCondition --> conditionsAreIdentical

    checkForCircularLogic --> TODO
    checkForConflictingDataType --> checkConflictingDatatypeUsageInConditions
    checkForConflictingDataType --> checkConflictingDatatypeUsageInActions
    checkForConflictingDataType --> checkConflictingDatatypeUsageInConditionsAndActions
    checkForConsistency --> checkForSelfContradiction
    checkForConsistency --> checkForConflictBetweenTwoRules
    checkForConsistency --> checkForConflictWithinOneRule
    checkForConsistency --> checkForCircularLogic
    checkForConsistency --> checkForConflictingDataType
    checkForConsistency --> checkForEmptyRulesets
    checkForConsistency --> checkForDecisionInputAndOutputProblems
    checkMutuallyExclusiveConditions --> lookForOverlapBetweenTwoConditions
    lookForOverlapBetweenTwoConditions --> lookForOverlapInConditionParts_AND
    lookForOverlapBetweenTwoConditions --> lookForOverlapBetweenLiteralAndVariable
    checkForConflictBetweenTwoRules --> checkOnePairOfRulesForConflict
    checkOnePairOfRulesForConflict --> findDisjointConditions
    checkOnePairOfRulesForConflict --> checkConflictingAction
    checkOnePairOfRulesForConflict --> lookForOverlappingConditionsBetweenTwoRules
    lookForOverlappingConditionsBetweenTwoRules --> findOverlappingConditions
    lookForOverlappingConditionsBetweenTwoRules --> checkConflictingAction
    lookForOverlappingConditionsBetweenTwoRules --> checkConflictingType
    findOverlappingConditions --> findRuleDifferences
    findOverlappingConditions --> lookForOverlapBetweenTwoConditions
    lookForOverlapBetweenTwoConditions --> lookForOverlapInConditionParts_AND
    lookForOverlapBetweenTwoConditions --> lookForOverlapBetweenLiteralAndVariable
    checkForSelfContradiction --> checkMutuallyExclusiveConditions
    checkForSelfContradiction --> checkMutuallyExclusiveActions
    lookForOverlapInConditionParts_AND --> overlappingRanges_twoRangeOperators_AND
    lookForOverlapInConditionParts_AND --> overlappingRanges_oneRangeOperator_AND
    lookForOverlapInConditionParts_AND --> overlappingRanges_sameOperator_AND
    lookForOverlapInConditionParts_AND --> overlappingRanges_differentOperator_AND
    checkForDecisionInputAndOutputProblems --> checkIfDecisionInputsAreSpecified
    checkForDecisionInputAndOutputProblems --> checkIfDecisionOutputsAreSpecified
    checkForDecisionInputAndOutputProblems --> checkIfAttributesShouldBeDecisionInputs
    checkForDecisionInputAndOutputProblems --> checkIfAttributesShouldBeDecisionOutputs
    checkForDecisionInputAndOutputProblems --> checkIfDecisionInputsAreUnused
    checkForDecisionInputAndOutputProblems --> checkIfDecisionOutputsAreUnused


    runSelfTests --> testTwoRanges_AND
    runSelfTests --> testDifferentOperators_AND
    runSelfTests --> testDifferentOperators_OR
    runSelfTests --> testOneRange_AND
    runSelfTests --> testSameOperators_AND
    runSelfTests --> testOneRange_OR
    runSelfTests --> testTwoRanges_OR
    runSelfTests --> testSameOperators_OR
    runSelfTests --> testLookForOverlapInConditionParts_OR
    runSelfTests --> testGapAnalysis_AroundOneConditionPart
    runSelfTests --> testGapAnalysis_BetweenTwoConditionParts

```

