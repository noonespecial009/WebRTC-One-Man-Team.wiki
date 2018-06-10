WebRTC is a media stack that allows for real time communication over the internet. Developers can build a single application that will work across different platforms as all of the major web browsers support webRTC. WebRTC abstracts an enormous amount of complexity allowing Users to access some pretty important services with a minimum amount of code. 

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


WebRTC relies on 'abstract signalling' to exchange 'session description' objects between peers. A server is needed to setup a peer to peer route.

![](https://hpbn.co/assets/diagrams/b8cf759a74914c66cec01d50b18de6e0.svg)