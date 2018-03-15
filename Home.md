SIT764 Spike Report

Spike Description:

Knowledge Spike: Research different types of project management methodologies to be able to decide which methodology should we use: either Waterfall, Agile or Lean.

Remove this text and the example below before you submit.
Eg. Technical Spike: Explore the various Messaging protocols for the project and determine if we should use AMQP, MQTT or STOMP.

Spike Reference

Reference not set yet.
Remove this text and the example below before you submit.
Eg. The code for the spike is in the spikes branch of the repository, commit c00f3ca9e63d7247a59bdd132e3c04b2103d9edd found at: https://github.com/lhoon/Project/commit/c00f3ca9e63d7247a59bdd132e3c04b2103d9edd

Pros and Cons

Remove this text and the example below before you submit.
Eg. AMQP
Pros: fine grained access and controls, reliability, interoperability
Cons: Too complex for our uses, messages are larger in size due to fine grained options

MQTT:
	Pros: fire and forget, small simple message footprint
	Cons: message simplicity might be a constraint, fire and forget might lead to unreliability if not handled properly

STOMP:
	Pros: simple header and body, interoperable, lightweight
	Cons: no queue support, send semantic destination string needs to map to specific things.


Recommendation:

Remove this text and the example below before you submit.
Eg. We should use MQTT for our purposes. Given our projects constraints, we do not need complex messaging. It is an acceptable trade-off to make, we gain smaller and simpler messages and can deal with message handling complexities using libraries.


