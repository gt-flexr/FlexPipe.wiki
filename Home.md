Welcome to the FlexPipe wiki!

# Tutorials
In [these tutorial examples](https://github.com/gt-flexr/FlexPipe/tree/main/examples), we present how to use FlexPipe with two sample kernels: *SourceKernel* and *SinkKernel*.
*SourceKernel* has a single output port (o1), generating a byte vector of the size 1920x1080x3 (corresponding to 1080p RGB image) and sending the vector downstream via the output port.
*SinkKernel* has a single input port (i1) that gets the generated vector and prints an element in the vector.

The tutorial series are the following.

- [Tutorial 1](https://github.com/gt-flexr/FlexPipe/wiki/Tutorial-1:-Simple-pipeline): Simple pipeline (Source->Sink)
- [Tutorial 2](https://github.com/gt-flexr/FlexPipe/wiki/Tutorial-2:-Simple-Pipeline-with-TCP): Simple pipeline, but with TCP
- [Tutorial 3](https://github.com/gt-flexr/FlexPipe/wiki/Tutorial-3:-Simple-Pipeline-with-RTP): Simple pipeline, but with RTP
- [Tutorial 4](https://github.com/gt-flexr/FlexPipe/wiki/Tutorial-4:-Simple-pipeline-with-non%E2%80%90blocking): Simple pipeline, but with different connection dependency
- [Tutorial 5](https://github.com/gt-flexr/FlexPipe/wiki/Tutorial-5:-Pipeline-branching-&-shm): Branching simple pipeline with shared-memory-based IPC for compatibility with other processes
- [Tutorial 6](https://github.com/gt-flexr/FlexPipe/wiki/Tutorial-6:-Custom-kernel-added-to-simple-pipeline): Custom kernel added to simple pipeline