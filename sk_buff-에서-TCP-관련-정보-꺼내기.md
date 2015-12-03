먼저 sk_buff에는 아래와 같은 함수가 있다.
static inline int skb_transport_offset(const struct sk_buff *skb)

1675 {
1676         return skb_transport_header(skb) - skb->data;
1677 }

즉 skb_transport_header(skb)가 transport에 관한 정보의 시작 포인터를 알려주고
skb->data는 마지막 포인터를 알려준다.

이제, 위의 정보를 tcp header protocol을 보면서 분석하면됨.
tcp header: https://www.google.co.kr/search?q=tcp+header+%EA%B5%AC%EC%A1%B0&tbm=isch&imgil=hOmcE1btyxiEDM%253A%253B7fNHjLuioG-wsM%253Bhttp%25253A%25252F%25252Flink2me.tistory.com%25252F41&source=iu&pf=m&fir=hOmcE1btyxiEDM%253A%252C7fNHjLuioG-wsM%252C_&biw=1920&bih=935&usg=__O8DoM-ROwOIjeGVENqkSytZSj2M%3D&ved=0ahUKEwjKlbLF1r_JAhVHG5QKHeVOBqkQyjcIKg&ei=bDNgVsqvJ8e20ATlnZnICg#imgrc=hOmcE1btyxiEDM%3A&usg=__O8DoM-ROwOIjeGVENqkSytZSj2M%3D