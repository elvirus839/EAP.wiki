## Version history
```
20-05-2018; 0.1a; Added version history

```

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

The tools that I've used for this part of our research are:
  * insulin pump (connected with OpenAPS)
  * An RTLSDR Usb stick (more info can be found [here](https://www.rtl-sdr.com/about-rtl-sdr/))
  * SDR# (tool for use with the RTLSDR stick)
  * A telescopic antenna
  * Audacity
  * Calculator
  * ESP32 processor
  * RFM69HCW radio

The RTLSDR is a 'software define radio', which can be set to any frequency (within the possible range). This includes the FM radio bands, but also others like 433MHz. SDR# Shows the activity on the specified frequency.

As a starting point, I recorded an example packet with the RTLSDR. According to the insulin pump's owner, it operated at 868MHz (medical band). And to no surprise, at the specified time (every 5 minutes) activity was to be seen in SDR#. I've recorded some of the data for use when the pump isn't near.

The recordings are standard wav files, which can be opened in Audacity.
[[/media/audacity_screenshot1.PNG|audacity screenshot 1]]

As seen in the image, the data is modulated as *AM*. As explained [here](https://www.diffen.com/difference/AM_vs_FM), Amplitude modulation makes use of the 'loudness' of the signal.
This means that a silent period is interpreted as a *0*, and a loud signal as a *1*. This is different from *FM*. Frequency Modulation makes use of the oscillation speed of the signal.
As the name implies, it changes the signal frequency. A high pitched noise is interpreted as a *1*, lower frequencies as a *0*.

Apart from the fact that the signal has 'spaces' inbetween a lot of the bits can mean two things:
  * The bits are indeed 101010
  * The data is so called *Manchester encoded*

  According to [this](http://www.erg.abdn.ac.uk/users/gorry/course/phy-pages/man.html) website, manchester encoding is a way of embedding the clock signal (data speed) in the data itself.
  a *1* is not simply a *high* signal, but a transition from high to low. For a *0* the opposite.

## Application layer: what does a packet look like

## Conversations: how to hold a conversation with the pump
