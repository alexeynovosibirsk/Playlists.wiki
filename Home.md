private Publishing publishing; \\ iface 
private Information information; \\testing class

`@BeforeEach`
`void setUp() {`
 `publishing = mock(Publishing.class);`
 `information = new Information(publishing);`
`}`

@Test
void sendInfoForPublishing() {
 Man man = new Man();
 doNothing().when(publishing).publishInformation(man);
 information.sendInfoForPublishing(man);
 verify(publishing, times(1)).publishInformation(man);``

