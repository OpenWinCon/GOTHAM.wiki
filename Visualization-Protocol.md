# GOTHAM Visualization Protocol

netScan은 완전 분산 환경에서 네트워크에 소속되어있는 모든 노드의 존재를 알기 위해서 고안된 GOTHAM의 Protocol입니다.
netScan은 UDP Protocol위에서 동작하며, 주로 broadcast를 사용합니다.

## premise

네트워크상의 모든 노드들은 L2 Broadcast를 통해 어떤 노드가 이웃해있는지 알 수 있습니다.

따라서 gotham에서는 이웃노드를 파악하기 위해 각각의 노드들은 정해진 주기로 자신이 살아있음을 밝히는 *AlivePing* 을 보내게 되고 이를 바탕으로 내 주변에 어떤 노드가 위치하는지 파악합니다.

### 파악하는 정보
* 노드의 MAC 주소 (기준값)
* 노드의 IP 주소
* 노드의 hostname
* 마지막으로 발견한 시간 (현재 노드의 timestamp 기준)

해당 정보는 MAC주소를 기반으로 DB에 저장되며, 추후에 이를 이용하여 네트워크 정보를 전달합니다.

## protocol

### 1. netScan Request

요청자는 네트워크 전체 대역에 UDP broadcast를 날리게 됩니다.

자세한 패킷은 [link](https://github.com/OpenWinCon/GOTHAM/wiki/GOTHAM-Packet-Format#netscan-request-type-10) 참조

### 2. netScan Response

netScan Request의 수신자는 UDP unicast로 다시 응답을 보내게 됩니다.
응답은 자기 자신의 정보와 함께 현재 파악한 노드들의 정보를 보내게 됩니다.

자세한 패킷은 [link](https://github.com/OpenWinCon/GOTHAM/wiki/GOTHAM-Packet-Format#netscan-request-type-11) 참조

## algorithm

### 최신성 유지

UDP broadcast의 응답은 network의 규모 (대체로 hop과 연관)에 따라 바로 올수도, 늦게 올수도 있습니다.
UDP의 특성, 특히 wireless환경상 메세지의 전달이 불규칙적이며, 나중에 보낸패킷이 먼저 도달할 수도, 중간에 증발할수도 있습니다.

이를 위해서 수신측은 response에 자신의 timestamp을 찍어서 보내게 됩니다.
따라서 Response에서 이전에 update했을때의 timestamp보다 과거의 response는 전부 drop하여 정보의 최신성을 유지합니다.

### Flight Time 계산

또한 네트워크의 상태를 계산하기 위해서 request에 현재 노드의 timestamp를 찍어 보내면, 수신측은 해당 timestamp를 그대로 response함으로써 패킷이 얼마의 시간차를 두고 들어왔는지 flight time(latency)을 계산할 수 있습니다.

### network graph 구성

network visualization 을 위해서는 netJSON [(link)](http://netjson.org/) 을 사용하므로 해당 포멧에 맞게, 그래프의 노드와 간선만 json타입으로 표기해주면 됩니다.

따라서 수신된 response에서 대상 노드의 정보를 그래프의 *"노드"* 로써 등록하고 인접 노드의 정보를 전부 그래프의 *"간선"* 으로써 등록해줍니다.

이때 아직 *"노드"* 로써 등록이 안된 노드가 *"간선"*으로 등록되는 경우가 생기는데, 이를 위하여 기본적으로 해당 노드를 "unconscious"상태로 등록해주고, 추 후 노드의 정보가 수신되었을때 "alive" 상태로 등록해줍니다.

## Appendix

### 노드의 상태

노드는 네트워크상에서 발견된경우, 발견되지 않은경우 로 나눕니다.
편의상 사전에 네트워크에 존재할것으로 예상하는 장비의 목록을 입력할 수 있기 때문에, 위의 2상태 말고도 "발견할 수 없는경우"에 해당하는 상태도 존재하게 됩니다.

#### 상태 목록
* alive : 발견된경우
* unconscious : 인접노드 테이블에는 존재하지만 응답이 없는 경우
* ghost : 네트워크 상에 있어야 하지만 없는 경우 (사전에 장비가 정의되어있는 경우에만 존재 가능) 

### 간선의 상태

간선은 다음과 같은 상태를 가질 수 있으며, 10분동안 응답이 없는 노드는 목록에서 삭제 되므로 아래의 상태를 적용받지 않습니다.

#### 상태 목록
* fresh : 10초 이내로 노드가 응답하여 저장된 상태입니다.
* old : 3분 이내로 노드가 응답하여 저장된 상태입니다.
* lost : 네트워크 상에서 전혀 찾을 수 없는경우

### 모든 노드가 찾아졌는지 알아보는 방법

10초간 더이상 response가 들어오지 않게 되면 broadcast에 대한 응답 phase가 끝났다고 가정하고 누락된 노드를 찾아보게 됩니다.
이때 만약, 어떠한 노드가 "인접노드"리스트에는 들어있지만 response를 보내지 않았다면 네트워크 상태에 의하여 응답을 못받았다고 간주하고, 해당 노드에 unicast를 바탕으로 10초간격으로 3회 재요청을 보내게 됩니다.
