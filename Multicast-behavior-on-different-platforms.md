This is a result table of MulticastSocket behavior investigation.

The first column in the table says if the address used was a loopback one.
Next 3 columns shows parameters:
* was loopbackMode requested?
* was `setInterface()` called?
* was a host used in `MultiSocket.bind()`?

The last 4 columns show when the multicast socket was able to receive a datagram sent from the same host.

| address              | loopbackModeEnabled | setInterface called | bind to explicit InetAddress | Solaris | Mac OS | Linux | Windows |
|--------------|---------------------|---------------------|------------------------------|---------|--------|-------|---------|
| non-loopback | FALSE               | FALSE               | FALSE                        | FALSE   | FALSE  | FALSE | FALSE   |
| non-loopback | FALSE               | FALSE               | TRUE                         | FALSE   | FALSE  | FALSE | FALSE   |
| non-loopback | FALSE               | TRUE                | FALSE                        | FALSE   | **TRUE**   | FALSE | FALSE   |
| non-loopback | FALSE               | TRUE                | TRUE                         | FALSE   | FALSE  | FALSE | FALSE   |
| non-loopback | TRUE                | FALSE               | FALSE                        | **TRUE**    | FALSE  | **TRUE**  | **TRUE**    |
| non-loopback | TRUE                | FALSE               | TRUE                         | FALSE   | FALSE  | FALSE | **TRUE**    |
| non-loopback | TRUE                | TRUE                | FALSE                        | **TRUE**    | **TRUE**   | **TRUE**  | **TRUE**    |
| non-loopback | TRUE                | TRUE                | TRUE                         | FALSE   | FALSE  | FALSE | FALSE   |
| loopback     | FALSE               | FALSE               | FALSE                        | FALSE   | FALSE  | FALSE | FALSE   |
| loopback     | FALSE               | FALSE               | TRUE                         | FALSE   | FALSE  | FALSE | FALSE   |
| loopback     | FALSE               | TRUE                | FALSE                        | FALSE   | FALSE  | FALSE | FALSE   |
| loopback     | FALSE               | TRUE                | TRUE                         | FALSE   | FALSE  | FALSE | FALSE   |
| loopback     | TRUE                | FALSE               | FALSE                        | **TRUE**    | FALSE  | **TRUE**  | **TRUE**    |
| loopback     | TRUE                | FALSE               | TRUE                         | FALSE   | FALSE  | FALSE | FALSE   |
| loopback     | TRUE                | TRUE                | FALSE                        | FALSE   | FALSE  | FALSE | **TRUE**    |
| loopback     | TRUE                | TRUE                | TRUE                         | FALSE   | FALSE  | FALSE | **TRUE**    |

So, in tests, Solaris and Linux behaved in the same way. Mac OS and Windows required different parameters to be configured.

*I used just 1 machine for each tested OS, so there may be other environmental effects I didn't notice.*

Sources for the testing: https://github.com/kwart/test-app/blob/61f0a634d1732311188b0a200f716bd9b391bf14/src/main/java/cz/cacek/test/App.java

This page was originally a GH issue comment: https://github.com/hazelcast/hazelcast/pull/19251#issuecomment-891375270