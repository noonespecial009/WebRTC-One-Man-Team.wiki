WebRTC is a media stack that allows for real time communication over the internet. Developers can build a single application that will work across different platforms as all of the major web browsers support webRTC. WebRTC abstracts an enormous amount of complexity allowing Users to access some pretty important services with a minimum amount of code. 

WebRTC functions primarily through three APIs:

**MediaStream:** Also called getUserMedia (or gUM), MediaStream is used for the acquisition of audio and video streams. Combined with the other APIs, gUM provides functionality. 

**RTCPeerConnection:** Plugging gUM into RTCPeerConnection allows for the communication of audio and video data over a peer to peer connection. RTCPeerConnection handles signal processing, like removing noise, by default. It also does codec handling. Peer to peer communication functions with methods to handle NATs and firewalls. Encryption is used for all audio, video and other data which is one way that webRTC provides security. Bandwidth management is another feature provided by the RTCPeerConnection API. All of these features can be setup in approximately 15 lines of code:

pc = new RTCPeerConnection(null);
***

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


**RTCDataChannel:** communication of arbitrary application data

WebRTC relies on 'abstract signalling' to exchange 'session description' objects between peers. A server is needed to setup a peer to peer route.

![](https://hpbn.co/assets/diagrams/b8cf759a74914c66cec01d50b18de6e0.svg)