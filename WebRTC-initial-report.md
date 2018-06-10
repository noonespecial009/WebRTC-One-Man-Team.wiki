WebRTC is a media stack that allows for real time communication over the internet. Developers can build a single application that will work across different platforms as all of the major web browsers support webRTC. WebRTC abstracts an enormous amount of complexity allowing Users to access some pretty important services with a minimum amount of code. 

WebRTC functions primarily through three APIs:

**MediaStream:** Also called getUserMedia (or gUM), MediaStream is used for the acquisition of audio and video streams. Combined with the other APIs, gUM provides functionality. 

**RTCPeerConnection:** Plugging gUM into RTCPeerConnection allows for the communication of audio and video data over a peer to peer connection. Two communicating peers both get streams from gUM. RTCPeerConnection takes care of signal processing like noise reduction and also handles codecs. Methods are included that provide for peer to peer connections through NATs and firewalls. Security includes the encryption of audio, video and other transmitted data. RTCPeerConnection also takes care of bandwidth management, with all of these feature needing only 15 lines of code to implement for a web developer.


**RTCDataChannel:** communication of arbitrary application data

WebRTC relies on 'abstract signalling' to exchange 'session description' objects between peers. A server is needed to setup a peer to peer route.

![](https://hpbn.co/assets/diagrams/b8cf759a74914c66cec01d50b18de6e0.svg)