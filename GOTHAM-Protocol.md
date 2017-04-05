# GOTHAM Packet Format

## Layer 2 (L2 EtherType : 0xFF01)
GOTHAM은 mac protocol부터 udp, http등 다양한 프로토콜로 구성 됩니다.

gotham에서 사용할 표준 MAC Protocol 입니다.

```
 +   0 OCTET   +      1      +      2      +      3      +
 +-------------+-------------+-------------+-------------+
 |                   Ethernet  Payload                   |
 +-------------------------------------------------------+
0|                   GOTHAM MAGIC CODE                   |
 |                          (4)                          |
 +-------------+-------------+---------------------------+
4| MessageType |  PacketVer  |       MessageLength       |
 |     (1)     |     (1)     |            (2)            |
 +-------------+-------------+---------------------------+
8|                        Payload                        |
 |                          (n)                          |
 +-------------------------------------------------------+
                     GOTHAM L2 Protocol
```
* 프로토콜 값 설명
  1. **Magic Code** : 해당 패킷이 GOTHAM 패킷인지 알아보기 위한 필드입니다. (고정 : 0xF90DDA3F)
  1. **Message Type** : payload의 타입을 결정 합니다.
  1. **Message Version** : payload의 버전을 결정 합니다.
  1. **Message Length** : payload의 크기를 기술 합니다.
  1. **Payload** : 실제 message가 실리는 공간입니다.

***

### AlivePing (MessageType: 0x01)

AlivePing은 MAC Protocol을 기반으로 주기적으로 broadcast 되어 집니다.
1hop 이내에 있는 인접노드들은 alive ping을 이용하여 해당 노드가 살아있는지, 사라졌는지를 판단하며 또한 자기 자신 주변에는 어떠한 노드들이 있는지를 파악할 수 있습니다.












