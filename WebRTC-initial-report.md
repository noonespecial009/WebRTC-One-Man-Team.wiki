

WebRTC is a media stack that allows for real time communication over the internet. Developers can build a single application that will work across different platforms as all of the major web browsers support WebRTC. WebRTC abstracts an enormous amount of complexity allowing Users to access some pretty important services with a minimum amount of code. 

WebRTC functions primarily through three APIs:

**MediaStream:** Also called getUserMedia (or gUM), MediaStream is used for the acquisition of audio and video streams. Combined with the other APIs, gUM provides functionality. 

**RTCPeerConnection:** Plugging gUM into RTCPeerConnection allows for the communication of audio and video data over a peer to peer connection. Two communicating peers both get their streams from gUM. RTCPeerConnection takes care of signal processing like noise reduction and also handles codecs. Methods are included that provide for peer to peer connections through NATs and firewalls. Security includes the encryption of audio, video and other transmitted data. RTCPeerConnection also takes care of bandwidth management. All of it's many features need only a few lines of code to be implemented for use by a web developer:

pc = new RTCPeerConnection(null);
pc.onaddstream = getRemoteStream;
pc.addStream(localStream);
pc.createOffer(gotOffer);

function gotOffer(desc) {
pc.setLocalDescription(desc);
sendOffer(desc);
}

function gotAnswer(desc) {
pc.setRemoteDescription(desc);
}

function gotRemoteStream(e) {
attachMediaStream(remoteVideo, e.stream);
}


**RTCDataChannel:** Provides communication of application data. RTCDataChannel is used with RTCPeerConnection. Developers can choose TCP or UDP, reliable or unreliable, versions. RTCDataChannel features ultra low latency and can even be used for file sharing. An example of this is ShareDrop.io where Users can share files with each other directly without the need for the data to ever touch a central server.


WebRTC relies on 'abstract signaling' to exchange 'session description' objects between peers. A server is needed to setup a peer to peer route.

For private IP addresses, WebRTC relies on STUN and TURN servers. A STUN server is used to find initial addresses located behind NAT. Occasionally when STUN doesn't work, TURN is used instead which uses server bandwidth to relay data. ICE is the system that uses STUN if it can and TURN otherwise. Google has a public STUN server that people can use ex: stun.I.google.com:19302. They also provide the source code so that organizations can setup their own TURN servers which was originally described in RFC 5766. 

https://github.com/coturn/coturn "This project evolved from rfc5766-turn-server project (https://code.google.com/p/rfc5766-turn-server/). There are many new advanced TURN specs which are going far beyond the original RFC 5766 document. This project takes the code of rfc5766-turn-server as the starter, and adds new advanced features to it."

RFC 7874: WebRTC Audio Codec and Processing Requirements, outlines some of WebRTC's audio and codec considerations. WebRTC utilizes both noise reduction and acoustic echo cancellation to improve the quality of audio streams, often transmitted by low quality webcam microphones. https://tools.ietf.org/html/rfc7874 

Peer5 is a startup that provides video streaming solutions that utilize WebRTC. Their product is being used presently by Dailymotion and offers increased video quality as a result of offloading up to 98% of a service's CDN bandwidth by turning Users into a p2p network that scales with demand. This is from their website, https://www.peer5.com/about :"Peer5 operates the world’s largest peer-to-peer (p2p) content delivery network. We believe that the only way to make streaming video as scalable as broadcast television -- able to reach hundreds of millions or billions of simultaneous viewers -- is to employ a p2p architecture that enables streaming capacity to grow proportionally with streaming demand."

![](https://hpbn.co/assets/diagrams/b8cf759a74914c66cec01d50b18de6e0.svg)

![](https://webrtc.org/assets/images/webrtc-public-diagram-for-website.png)