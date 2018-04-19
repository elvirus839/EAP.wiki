# Introduction
In this research document, we are going to explore the protocol that The insulin pumps are using. Since the project is based on the OpenAPS project (which does the same thing, but on Linux) We will be using that as one of our main sources of information.

OpenAPS is a project that focuses on the communication with insulin pumps. The insulin pump of interest has a security hole (only on the older firmware versions) that, when exploited, makes it possible to send commands to the insulin pump. This ranges from requesting its name to setting the current insulin value. 

We are aiming to 'abuse' this old vulnerability to ease the life of diabetes type 1 patients. By using this vulnerability, we should (as OpenAPS does) detect when the insulin level should be adjusted, and adaptively do so during the day. 


# Our main question: How can we communicate with the pump
The communication has different aspects on 'how it works'. We can use these aspects to divide our main question into different smaller research questions.
  * Bits, bit rates, modulation and frequencies: how does the communication work on a hardware level
  * Application layer: what does a packet look like
  * Conversations: how to hold a conversation with the pump

We are going to explore these sub questions one by one, and afterwards, we'll conclude our findings.

## Bits, bit rates and modulation: how does the protocol work on a hardware level
To get to know how the hardware layer of the protocol works, we need to look at the existing reverse engineering samples and recordings.
## Application layer: what does a packet look like

## Conversations: how to hold a conversation with the pump
