A Test section of a TestScript can be conditional with the following coding.  This is an extension of the FHIR standard and only supported by the Asbestos TestScript engine.

## Conditional Coding of a Test element

    <test>
        <modifierExtension url="https://github.com/usnistgov/asbestos/wiki/TestScript-Conditional">
            <valueString value="#condition"/>
        </modifierExtension>
    </test>

The URL identifies it as a conditional and the value identifies the contained TestScript holding the condition.

## Semantics

With the two parts, a Test element referencing a condition TestScript and the condition TestScript, the semantics are:

    if (condition)
    then execute Test Element

## Coding of the condition

The condition is a Contained element (at the top of the TestScript) holding its own TestScript.  This contained TestScript (conditional) shall:

1. Have an id so it can be referenced
2. Have a single test element
3. The test element shall have zero or more action.operation elements
4. The test element shall have one or more action.assert elements

The condition is true when all action.assert element pass. The first action.assert that fails short cuts the execution of the overall condition (action.operations and action.asserts).

## Example

    <TestScript>
        <contained>
		<TestScript>
			<id value="patientNeedsLoading"/>
			<test>
				<description value="patient needs loading"/>
				<action>
					<operation>
					   <!-- omitted -->
					</operation>
				</action>
				<action>
					<assert>
					   <!-- omitted -->						
					</assert>
				</action>
			</test>
		</TestScript>
	</contained>
        <test>
		<modifierExtension url="https://github.com/usnistgov/asbestos/wiki/TestScript-Conditional">     
			<valueString value="#patientNeedsLoading"/>  
		</modifierExtension>
		<action>
			<operation>
                            <!-- omitted -->
			</operation>
		</action>
	</test>
    </TestScript>