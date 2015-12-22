<pre>struct ieee80211_hdr * mymac_hdr = (struct ieee80211_hdr *)(skb->data);
        struct iphdr * myiph = (struct iphdr *)(skb_network_header(skb));
        struct tcphdr * mytcph = (struct tcphdr *)(skb_transport_header(skb));</pre>
먼저 tcp 관련 skb를 출력할 때, mac header는 skb->skb_mac_header(skb) 접근 할 시에 주소가 밀리는 현상을 발견했다.<p>
ip, tcp 정보가 없는 packet의 경우에는 skb_mac_header가 올바르게 처음 주소를 가리키는데, 이상하게 ip, tcp header가 있는 packet은 skb_mac_header이 2바이트 이후 주소를 가리킨다. skb->data부터 데이터를 hex로 쭉 뽑아서 wireshark와 비교 분석한 결과, skb->data가 실제 mac header의 시작 주소가 됨을 알 수 있었다.<p>
network와 transport는 올바르게 시작주소를 가리켰다. 그 후, 각 타입에 맞게 casting을 해준 후, 구조체로 접근하여 데이터를 출력하엿다.<p>