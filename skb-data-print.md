<pre>struct ieee80211_hdr * mymac_hdr = (struct ieee80211_hdr *)(skb->data);
        struct iphdr * myiph = (struct iphdr *)(skb_network_header(skb));
        struct tcphdr * mytcph = (struct tcphdr *)(skb_transport_header(skb));</pre>
