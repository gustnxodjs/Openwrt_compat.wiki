<pre>struct ieee80211_hdr * mymac_hdr = (struct ieee80211_hdr *)(skb->data);
        struct iphdr * myiph = (struct iphdr *)(skb_network_header(skb));
        struct tcphdr * mytcph = (struct tcphdr *)(skb_transport_header(skb));</pre>
먼저 tcp 관련 skb를 출력할 때, mac header는 skb->skb_mac_header(skb) 접근 할 시에 주소가 밀리는 현상을 발견했다.<p>
ip, tcp 정보가 없는 packet의 경우에는 skb_mac_header가 올바르게 처음 주소를 가리키는데, 이상하게 ip, tcp header가 있는 packet은 skb_mac_header이 2바이트 이후 주소를 가리킨다. skb->data부터 데이터를 hex로 쭉 뽑아서 wireshark와 비교 분석한 결과, skb->data가 실제 mac header의 시작 주소가 됨을 알 수 있었다.<p>
network와 transport는 올바르게 시작주소를 가리켰다. 그 후, 각 타입에 맞게 casting을 해준 후, 구조체로 접근하여 데이터를 출력하엿다.<p>
<pre>if(myiph->protocol == 0x06)</pre>
이 것을 통해 protocol이 tcp인 packet만 정보를 출력하게 했다.<p>
<pre>
 printk(KERN_INFO "mac header\n");
	printk(KERN_INFO "frame_control : 0x%04x\n", (mymac_hdr->frame_control));
	printk(KERN_INFO "duration_id: 0x%04x\n", (mymac_hdr->duration_id));
        printk(KERN_INFO "addr1 : %02x:%02x:%02x:%02x:%02x:%02x\n", mymac_hdr->addr1[0], mymac_hdr->addr1[1], mymac_hdr->addr1[2], mymac_hdr->addr1[3], mymac_hdr->addr1[4], mymac_hdr->addr1[5]); 
        printk(KERN_INFO "addr2 : %02x:%02x:%02x:%02x:%02x:%02x\n", mymac_hdr->addr2[0], mymac_hdr->addr2[1], mymac_hdr->addr2[2], mymac_hdr->addr2[3], mymac_hdr->addr2[4], mymac_hdr->addr2[5]); 
        printk(KERN_INFO "addr3 : %02x:%02x:%02x:%02x:%02x:%02x\n", mymac_hdr->addr3[0], mymac_hdr->addr3[1], mymac_hdr->addr3[2], mymac_hdr->addr3[3], mymac_hdr->addr3[4], mymac_hdr->addr3[5]); 
        printk(KERN_INFO "addr4 : %02x:%02x:%02x:%02x:%02x:%02x\n", mymac_hdr->addr4[0], mymac_hdr->addr4[1], mymac_hdr->addr4[2], mymac_hdr->addr4[3], mymac_hdr->addr4[4], mymac_hdr->addr4[5]); 
	    printk(KERN_INFO "seq_ctrl: 0x%04x\n", htons(mymac_hdr->seq_ctrl));</pre>

ieee80211에 선언된 mac header의 정보들을 뽑아냈다.<p>


<pre>        printk(KERN_INFO "network========================================\n");
        printk(KERN_INFO "IP header\n");
        printk(KERN_INFO "Ip Header length iph : %01x Bytes\n", (myiph->ihl)<<2);
        printk(KERN_INFO "version: %01x\n", myiph->version);
        printk(KERN_INFO "tos: Type of Service tos : %X\n", ntohs(myiph->tos));
        printk(KERN_INFO "Total length tot_len : %04x Bytes\n", ntohs(myiph->tot_len));
        printk(KERN_INFO "Id : %d\n", ntohs(myiph->id));
        printk(KERN_INFO "Fragment offset : 0x%04X\n", ntohs(myiph->frag_off));
        printk(KERN_INFO "TTL : %d sec\n", myiph->ttl);
        printk(KERN_INFO "Protocol : %d\n", myiph->protocol);
        printk(KERN_INFO "Checksum : %d\n", myiph->check);
        
        printk(KERN_INFO "saddr : %d.%d.%d.%d\n", (((myiph->saddr)>>24)&0xFF),(((myiph->saddr)>>16)&0xFF),(((myiph->saddr)>>8)&0xFF),(((myiph->saddr)>>0)&0xFF));
        printk(KERN_INFO "daddr : %d.%d.%d.%d\n", (((myiph->daddr)>>24)&0xFF),(((myiph->daddr)>>16)&0xFF),(((myiph->daddr)>>8)&0xFF),(((myiph->daddr)>>0)&0xFF));</pre>
ip header의 경우도 구조체에 있는 모든 변수를 뽑아냈고, 주소를 dot decimal로 보기위해 shift와 &를 이용해 출력했다.

<pre>
  
        printk(KERN_INFO "transport========================================\n");
        printk(KERN_INFO "TCP src : %hu, TCP dst : %hu\n",ntohs(mytcph->source),ntohs(mytcph->dest));
        printk(KERN_INFO "TCP seq : %u, TCP ack seq : %u\n", ntohl(mytcph->seq), ntohl(mytcph->ack_seq));
        printk(KERN_INFO "TCP doff : %hu, TCP window : %hu\n",ntohs((mytcph->doff)<<2),ntohs(mytcph->window));
        printk(KERN_INFO "TCP check : 0x%hx, TCP urg_ptr : %hu\n",ntohs(mytcph->check),ntohs(mytcph->urg_ptr));</pre>

tcp header의 구조체이다. src, dst는 port number이다.<p>
Tcp data의 ack_seq가 우리가 만들 ack의 seq_num이고 Tcp seq_num에다가 data room에서 header을 제외한 값을 더한 것이 우리가 만들 ack의 ack_seq이 될 것이다.<p>