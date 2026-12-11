---
title: Download an Object
description: Download a pinned object from the Sia network by Object ID.
---

# Download an Object

Once your app has stored an object, getting it back is straightforward: look it up by its Object ID and download it. The SDK handles all network coordination — it finds the object’s encrypted pieces, fetches them from storage providers, verifies them, and decrypts the data locally.

Downloads return a reader that streams decrypted bytes as they arrive. Copy the reader into any destination — an in-memory buffer, a file, or another writable sink — so you can pull small objects fully into memory or stream large ones straight to disk.

## Prerequisites

Before proceeding, ensure you have:

  * An [App Key](./connect-to-an-indexer.md) returned from a successful connection to an indexer.
  * An [Object ID](./upload-an-object.md) from an object pinned to your account.

Once ready, you can download the object into memory, into a file, or into another writable destination supported by your SDK.

## Example

=== "Rust"
    ```rust
    use sia_storage::{app_id, AppKey, AppMetadata, Builder, DownloadOptions, Hash256};
    use std::io::{self, Write};
    use std::str::FromStr;

    const INDEXER_URL: &str = "https://sia.storage";

    const APP_META: AppMetadata = AppMetadata {
        // Replace `app_id` with your real 32-byte App ID (hex-encoded, 64 chars).
        // Generate this ONCE and keep it stable forever for your app.
        id: app_id!("0000000000000000000000000000000000000000000000000000000000000000"),
        name: "My App",
        description: "Demo application",
        service_url: "https://example.com",
        logo_url: None,
        callback_url: None,
    };

    #[tokio::main(flavor = "multi_thread")]
    async fn main() -> Result<(), Box<dyn std::error::Error>> {
        // Create a builder that can reconnect using an existing App Key
        let builder = Builder::new(INDEXER_URL, APP_META)?;

        // Ask the user for their App Key
        print!("Enter your App Key (hex): ");
        io::stdout().flush()?;
        let mut app_key_hex = String::new();
        io::stdin().read_line(&mut app_key_hex)?;
        let app_key_hex = app_key_hex.trim();

        let mut seed = [0u8; 32];
        hex::decode_to_slice(app_key_hex, &mut seed)?;
        let app_key = AppKey::import(seed);

        // Reconnect using the App Key
        let sdk = match builder.connected(&app_key).await? {
            Some(sdk) => sdk,
            None => {
                return Err(io::Error::new(
                    io::ErrorKind::PermissionDenied,
                    "invalid App Key",
                )
                .into())
            }
        };

        println!("\nApp Connected!");

        // Ask the user for the Object ID to download
        print!("Enter the Object ID to download: ");
        io::stdout().flush()?;
        let mut object_id = String::new();
        io::stdin().read_line(&mut object_id)?;
        let object_id = Hash256::from_str(object_id.trim())?;

        // Look up the object from the indexer
        let obj = sdk.object(&object_id).await?;

        // Download the object into memory
        let mut reader = sdk.download(&obj, DownloadOptions::default())?;
        let mut bytes = Vec::new();
        tokio::io::copy(&mut reader, &mut bytes).await?;

        println!("\nObject downloaded!");
        println!(" - Contents: {}", String::from_utf8_lossy(&bytes));

        Ok(())
    }
    ```
=== "Go"
    ```go
    package main

    import (
        "bufio"
        "bytes"
        "context"
        "encoding/hex"
        "errors"
        "fmt"
        "os"
        "strings"

        "go.sia.tech/core/types"
        "go.sia.tech/siastorage"
    )

    const indexerURL = "https://sia.storage"

    // Replace this with your real 32-byte App ID (hex-encoded, 64 chars).
    // Generate this ONCE and keep it stable forever for your app.
    // Example: openssl rand -hex 32
    const appIDHex = "0000000000000000000000000000000000000000000000000000000000000000"

    // Parse the App ID once at startup.
    var appID = func() (id types.Hash256) {
        if err := id.UnmarshalText([]byte(appIDHex)); err != nil {
            panic(err)
        }
        return
    }()

    func main() {
        ctx := context.Background()
        stdin := bufio.NewReader(os.Stdin)

        // Create a builder to manage SDK access.
        builder, err := siastorage.NewBuilder(indexerURL, siastorage.AppMetadata{
            AppID:       appID,
            Name:        "My App",
            Description: "Demo application",
            ServiceURL:  "https://example.com",
        })
        if err != nil {
            panic(err)
        }
        defer builder.Close()

        // Ask the user for the App Key printed by connect-to-an-indexer.
        fmt.Print("Enter your App Key (hex): ")
        appKeyHex, err := stdin.ReadString('\n')
        if err != nil {
            panic(err)
        }
        appKeyHex = strings.TrimSpace(appKeyHex)

        appKeySeed, err := hex.DecodeString(appKeyHex)
        if err != nil {
            panic(err)
        }
        if len(appKeySeed) != 32 {
            panic("app key must be 32 bytes (64 hex chars)")
        }

        // Reconnect using the stored App Key.
        client, err := builder.Connect(ctx, types.NewPrivateKeyFromSeed(appKeySeed))
        if errors.Is(err, siastorage.ErrUnauthorized) {
            panic("App Key is not connected to this app on this indexer. Run connect-to-an-indexer first.")
        } else if err != nil {
            panic(err)
        }
        defer client.Close()

        fmt.Println("\nApp Connected!")

        // Ask the user for the Object ID to download.
        fmt.Print("Enter the Object ID to download: ")
        objectIDText, err := stdin.ReadString('\n')
        if err != nil {
            panic(err)
        }
        objectIDText = strings.TrimSpace(objectIDText)

        var objectID types.Hash256
        if err := objectID.UnmarshalText([]byte(objectIDText)); err != nil {
            panic(err)
        }

        // Look up the object from the indexer.
        obj, err := client.Object(ctx, objectID)
        if err != nil {
            panic(err)
        }

        // Download returns an io.ReadCloser; always close it to release resources.
        rc, err := client.Download(ctx, obj)
        if err != nil {
            panic(err)
        }
        defer rc.Close()

        // Copy the decrypted stream into an in-memory buffer.
        var buf bytes.Buffer
        if _, err := buf.ReadFrom(rc); err != nil {
            panic(err)
        }

        fmt.Println("\nObject downloaded!")
        fmt.Println(" - Contents:", buf.String())
    }
    ```
=== "Python"
    ```python
    import asyncio

    from sia_storage import (
        Builder,
        AppMetadata,
        AppKey,
        DownloadOptions,
    )

    async def main():
        # Configure your app identity details
        meta = AppMetadata(
            # Replace this with your real 32-byte App ID (hex-encoded, 64 chars).
            # Generate this ONCE and keep it stable forever for your app.
            id=bytes.fromhex("0000000000000000000000000000000000000000000000000000000000000000"),
            name="My App",
            description="Demo application",
            service_url="https://example.com",
            logo_url=None,
            callback_url=None,
        )

        # Create a builder to manage the connection flow
        builder = Builder("https://sia.storage", meta)

        # Ask the user for their App Key
        app_key_hex = input("\nEnter your App Key (hex): ").strip()
        app_key = AppKey(bytes.fromhex(app_key_hex))

        # Connect using the existing App Key
        sdk = await builder.connected(app_key)
        if sdk is None:
            raise Exception(
                "\nApp Key is not connected to this app on this indexer."
                "\nRun connect-to-an-indexer.py first to approve and register the app."
            )

        print("\nApp Connected!")

        object_id = input("\nEnter the Object ID to download: ").strip()

        # Look up the object from the indexer
        obj = await sdk.object(object_id)

        async with sdk.download(obj, DownloadOptions()) as d:
            data = await d.read_all()

        print("\nObject downloaded!")
        print(" - Contents:", data.decode())

    asyncio.run(main())
    ```
=== "Dart"
    ```dart
    import 'dart:convert';
    import 'dart:io';
    import 'dart:typed_data';
    import 'package:convert/convert.dart';
    import 'package:sia_storage/sia_storage.dart';

    // Replace with your real 32-byte App ID (hex-encoded, 64 chars).
    // Generate this ONCE and keep it stable forever for your app.
    const appIdHex =
        '0000000000000000000000000000000000000000000000000000000000000000';

    Future<void> main() async {
      final appMeta = AppMetadata(
        id: Uint8List.fromList(hex.decode(appIdHex)),
        name: 'My App',
        description: 'Demo application',
        serviceUrl: 'https://example.com',
      );

      final builder = await Sia.builder(
        indexerUrl: 'https://sia.storage',
        appMeta: appMeta,
      );

      // Ask the user for their App Key
      stdout.write('Enter your App Key (hex): ');
      final appKeyHex = stdin.readLineSync()?.trim() ?? '';
      final appKey = await Sia.appKey(Uint8List.fromList(hex.decode(appKeyHex)));

      // Reconnect using the App Key
      final sdk = await builder.connected(appKey: appKey);
      if (sdk == null) {
        stderr.writeln(
          'App Key is not connected to this app on this indexer.\n'
          'Run connect-to-an-indexer.dart first to approve and register the app.',
        );
        exit(1);
      }

      print('\nApp Connected!');

      // Ask the user for the Object ID to download
      stdout.write('Enter the Object ID to download: ');
      final objectId = stdin.readLineSync()?.trim() ?? '';

      // Look up the object from the indexer
      final obj = await sdk.object(key: objectId);

      // Download the object into memory
      final dl = sdk.download(object: obj);
      final buffer = <int>[];
      await for (final chunk in dl.data) {
        buffer.addAll(chunk);
      }

      print('\nObject downloaded!');
      print(' - Contents: ${utf8.decode(Uint8List.fromList(buffer))}');

      Sia.dispose();
    }
    ```
=== "JavaScript (Node)"
    ```javascript
    import { Builder, AppKey, initSia } from '@siafoundation/sia-storage'
    import { createInterface } from 'node:readline/promises'
    import { stdin as input, stdout as output } from 'node:process'

    // Initialize the SDK (loads the WASM module in browser environments).
    await initSia()

    const appMeta = {
      // Replace `appId` with your real 32-byte App ID (hex-encoded, 64 chars).
      // Generate this ONCE and keep it stable forever for your app.
      id: Buffer.from('0000000000000000000000000000000000000000000000000000000000000000', 'hex'),
      name: 'My App',
      description: 'Demo application',
      serviceUrl: 'https://example.com',
    }

    const rl = createInterface({ input, output })

    // Ask the user for their App Key
    const appKeyHex = (await rl.question('\nEnter your App Key (hex): ')).trim()
    const appKey = new AppKey(Buffer.from(appKeyHex, 'hex'))

    // Reconnect using the App Key
    const sdk = await new Builder('https://sia.storage', appMeta).connected(appKey)
    if (!sdk) {
      throw new Error(
        'App Key is not connected to this app on this indexer.\n' +
          'Run connect-to-an-indexer.js first to approve and register the app.',
      )
    }

    console.log('\nApp Connected!')

    // Ask the user for the Object ID to download
    const objectId = (await rl.question('\nEnter the Object ID to download: ')).trim()

    // Look up the object from the indexer
    const obj = await sdk.object(objectId)

    // Download returns a ReadableStream; collect the bytes into a string
    const stream = sdk.download(obj)
    const text = await new Response(stream).text()

    console.log('\nObject downloaded!')
    console.log(' - Contents:', text)

    rl.close()
    ```
=== "JavaScript (Browser)"
    ```javascript
    import { Builder, AppKey, initSia } from '@siafoundation/sia-storage'
 
    // Initialize the SDK (loads the WASM module).
    await initSia()
 
    const appMeta = {
      // Replace `appId` with your real 32-byte App ID (hex-encoded, 64 chars).
      // Generate this ONCE and keep it stable forever for your app.
      appId: '0000000000000000000000000000000000000000000000000000000000000000',
      name: 'My App',
      description: 'Demo application',
      serviceUrl: 'https://example.com',
    }
 
    // Load the App Key from wherever you stored it during connect
    const appKeyHex = localStorage.getItem('appKey')
    if (!appKeyHex) {
      throw new Error('No App Key stored. Run the Connect a Storage Account flow first.')
    }
    const appKey = new AppKey(Uint8Array.fromHex(appKeyHex))
 
    // Reconnect using the App Key
    const sdk = await new Builder('https://sia.storage', appMeta).connected(appKey)
    if (!sdk) {
      throw new Error('App Key is not connected to this app on this indexer.')
    }
 
    console.log('App Connected!')
 
    // Ask the user for the Object ID to download
    const objectId = (prompt('Enter the Object ID to download:') ?? '').trim()
 
    // Look up the object from the indexer
    const obj = await sdk.object(objectId)
 
    // Download returns a ReadableStream; collect the bytes into a string
    const stream = sdk.download(obj)
    const text = await new Response(stream).text()
 
    console.log('Object downloaded!')
    console.log(' - Contents:', text)
    ```

## Understand what happened

The object came back without the indexer or any storage provider ever seeing its contents. Along the way, the SDK:

* Looked up the object’s slab layout from the indexer using the Object ID.
* Fetched encrypted shards from storage providers and verified their integrity.
* Reconstructed and decrypted the data locally, on the device.

Because objects are [erasure-coded](../core-concepts/erasure-coding.md), the SDK only needs a subset of each slab’s shards to reconstruct the data. It requests more than it needs and uses the first ones to arrive, so slow or unreachable providers don’t block the download.

From here, you can attach application-defined, encrypted metadata with the [Object Metadata](../recipes/object-metadata.md) recipe, [share an object](../recipes/share-an-object.md) with a link, or read how [indexers](../core-concepts/indexers.md) keep your data healthy.