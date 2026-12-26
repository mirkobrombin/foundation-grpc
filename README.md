# gRPC

A gRPC client and server for Foundation: calls with one message or many on
either side, deadlines, metadata, and errors that programs understand.

- `Open` makes a client for a server that `To` describes. Any number of tasks
  can use its `Handle` through clones, over one connection.
- `Ask` sends one message and waits for the one that answers it.
- `Flow` starts a call whose messages come and go one by one: `Sends` takes
  them, and `Events` gives the metadata, the messages and the end.
- `New` makes the request for a method, with its `Metadata` and a `Timeout` for
  the whole call, which the server hears of.
- `Listen` starts a server that `At` describes. Its `Calls` give the calls of
  all clients.
- `Answer` sends what comes back: `Reply` with the only message, or `Begin`,
  `Send` and `End`.
- A `Status` tells how a call ended. `Fail` makes one from a code, such as that
  of `NotFound`, and from words.
- `AddBinary` and `BinaryAt` are for metadata that is no text.

Messages are bytes. Most services use Protocol Buffers for them, for which there
is the package `protobuf`.

A client that goes away or runs out of time ends its call, and the server finds
that in the `Events`. A server that drops an `Answer` before its end tells the
client that something went wrong. A call that the server has not touched is sent
again on its own, and no other is.

Messages may have 4 MiB unless `Limit` says otherwise, also once they are
unpacked. `IsPacked` packs those that are sent with gzip. A server only does so
for clients that know it, while a client must know that the server does.

There is no code generator, balancing between servers, or gRPC-Web.

## Use

```text
dependency crew ^0.1.2 registry foundation
dependency grpc ^0.1.0 registry foundation
dependency octets ^0.1.5 registry foundation
dependency protobuf ^0.1.1 registry foundation
```

A client, and a server for the greeter that all gRPC guides start with:

```foundation
import crew
import grpc
import octets
import protobuf

// Writes a message with one text, as both sides of the greeter use it.
fn messageOf(words String) octets.Octets {
    var out = protobuf.NewWriter()
    out.Text(1, words)
    octets.FromBytes(out.Finish())
}

fn wordsOf(message octets.Octets) String {
    var reader = protobuf.NewReader(message.Bytes())
    const read = reader.Next() else {
        return ""
    }
    const field = read else {
        return ""
    }
    field.Text()
}

task ask($handle grpc.Handle) void {
    const request = grpc.New("helloworld.Greeter/SayHello")
    const asking = handle.Ask($request, messageOf("Ada"))
    const asked = $asking.wait()
    match asked {
        Ok(reply): print(wordsOf(reply.Message))
        Err(status): print(grpc.Reason(status))
    }
}

task greet($call grpc.Call) void {
    const grpc.Call {
        Method Metadata Timeout Events Reading Answer
    } = call
    var answer = Answer
    var status = grpc.Fail(grpc.Unimplemented(), "there is no " + Method)
    while Method == "helloworld.Greeter/SayHello" {
        const received = Events.receive()
        const event = received else {
            return
        }
        match event {
            Metadata(headers): {}
            Message(data): {
                const words = "Hello " + wordsOf(data)
                const replying = answer.Reply(messageOf(words))
                const replied = $replying.wait()
                // The client may be gone.
                discard replied
                return
            }
            End(why): {
                status = why
                break
            }
        }
    }
    const ending = answer.End(status)
    const ended = $ending.wait()
    // The same as above.
    discard ended
}

task serve() void {
    const listened = grpc.Listen(grpc.At("0.0.0.0", 50051))
    const server = listened else {
        print("cannot listen")
        return
    }
    const grpc.Server { Port Calls Running } = server
    const keeper = crew.Keep()
    const tasks = keeper.Tasks.clone()
    while true {
        const received = Calls.receive()
        const call = received else {
            break
        }
        const sent = tasks.send(spawn greet($call))
        sent else {
            break
        }
    }
}
```

Both sides were tried with the interoperability programs of gRPC for Go 1.65,
with TLS and without, and with messages packed by either side.

## License

MIT OR Apache-2.0.
