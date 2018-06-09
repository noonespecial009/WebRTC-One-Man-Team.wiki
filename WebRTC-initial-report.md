WebRTC functions primarily through three APIs:

MediaStream: acquisition of audio and video streams

RTCPeerConnection: communication of audio and video data

RTCDataChannel: communication of arbitrary application data

WebRTC relies on 'abstract signalling' to exchange 'session description' objects between peers. A server is needed to setup a peer to peer route.

![](https://hpbn.co/assets/diagrams/b8cf759a74914c66cec01d50b18de6e0.svg)