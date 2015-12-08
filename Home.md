# Welcome
_This page is no longer kept current.  Please refer to the [BOOM project](http://boom.cs.berkeley.edu) pages for more recent work._

We design high-level programming languages and runtime systems to make it easy to build complex distributed and parallel programs.

 * [People](http://boom.cs.berkeley.edu/people.html )
 * [Papers and Talks](http://boom.cs.berkeley.edu/papers.html)

## BOOM and Bloom
Our newest effort, [BOOM](http://boom.cs.berkeley.edu), is an exploration of how data-centric programming methodology can make Cloud Computing an accessible platform for developer innovation.  For an example, see our [Eurosys '10 paper on BOOM Analytics](http://db.cs.berkeley.edu/papers/eurosys10-boom.pdf) or the more specific [NetDB '09 paper on MultiPaxos and 2PC](http://db.cs.berkeley.edu/papers/netdb09-idodeclare.pdf).

The language environment for BOOM is called [Bloom](http://bloom-lang.org).  Bloom is based on a fully declarative logic language called Dedalus, which is described in a [technical report](http://www.eecs.berkeley.edu/Pubs/TechRpts/2009/EECS-2009-173.html), but is designed to be programmer-friendly.

[Dated instructions for setting up the BOOM File System](https://github.com/declarativitydotnet/declarativity/wiki/BFS-Instructions) described in our [Eurosys '10 paper](http://db.cs.berkeley.edu/papers/eurosys10-boom.pdf).


## P2
*The P2 project is complete, and the software no longer supported.  Users interested in an Overlog runtime system should consider using the new [JOL](https://github.com/declarativitydotnet/declarativity/tree/master/lincoln/java/trunk) interpreter, and/or getting in touch with members of the BOOM team.*

The [P2 declarative networking system](http://p2.cs.berkeley.edu), and its language, Overlog, are targeted at the development of Internet overlay networks (multicast, distributed hash tables, etc.) and distributed systems protocols (Paxos consensus).  As an example, see the [Overlog code for the Chord distributed hash table](https://github.com/declarativitydotnet/declarativity/blob/master/p2/trunk/doc/chord.olg), which emulates [MIT's C++ implementation](http://hg.pdos.csail.mit.edu/hg/dht) in 50-100x less code.

 * [P2 Troubleshooting](https://github.com/declarativitydotnet/declarativity/wiki/P2-Troubleshooting)

## DSN
_The DSN project is complete, and the software no longer supported._

[DSN](http://db.cs.berkeley.edu/dsn/) and its language, Snlog, are for use in wireless sensor network devices running the [TinyOS](http://www.tinyos.net) operating system.  Snlog makes it easy to program wireless network stacks and distributed applications in an embedded operating system.

## MUNDO
MUNDO is the NSF-funded project on Managing Uncertainty in Networks with Declarative Overlays, led by [Joe Hellerstein](http://db.cs.berkeley.edu/jmh) at Berkeley and [Carlos Guestrin](http://www.cs.cmu.edu/~guestrin) at CMU

## Resources
 * [Bibliography of Declarative Networking](http://db.cs.berkeley.edu/jmh/declarativity)

## Acknowledgments
Work funded in part by grants from the National Science Foundation, the Air Force Office of Scientific Research, and gifts from Microsoft, Yahoo and Intel.