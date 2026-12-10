---
title: Share with a Sharing Key
description: Give someone read-only access to a set of objects with a sharing key, then detach objects or revoke the key when access should end.
---

# Share with a Sharing Key

A sharing key gives someone read-only access to a set of [objects](../core-concepts/objects.md) you choose. Unlike a [share URL](./share-an-object.md), you can take that access back: revoke the key at any time, or give it an expiry. Revoking ends access through the key, but not to objects a recipient already [pinned](../core-concepts/pinning.md) into an account of their own. The recipient needs only the indexer URL and the key's seed. They don't need an account or your approval, and your account pays for their downloads.

The owner snippets assume a [connected SDK](../quickstart/connect-to-an-indexer.md) named `sdk` (`client` and `ctx` in Go), objects you've already [pinned](../core-concepts/pinning.md) in `objects`, and the ID of one of them in `object_id` (`objectID` in Go, `objectId` in Dart and JavaScript). The recipient snippets assume the seed as a hex string in `seed_hex` (`seedHex` in Go, Dart and Node).

> [!WARNING]
> **The seed is the credential.** Anyone who has it can read every object attached to the key until you revoke the key or it expires. Send it only over a channel you'd trust with a password.

## Create a key and attach objects

Give the key a description so you can tell your keys apart later, and an expiry if access should end on its own. Only pinned objects can be attached.

=== "Rust"
    ```rust
    use sia_storage::{SharingKeyOptions, Utc};
    use std::time::Duration;

    // The key stops working after 7 days. Use None for a key that never expires.
    let key = sdk
        .create_sharing_key(SharingKeyOptions {
            description: "Project files for review".into(),
            expires_at: Some(Utc::now() + Duration::from_secs(7 * 24 * 60 * 60)),
        })
        .await?;

    // Attach pinned objects. The recipient can read only what's attached.
    for obj in &objects {
        sdk.share_object(&key, obj).await?;
    }

    // The seed is the whole credential. Send it to the recipient.
    println!("Sharing key seed: {}", hex::encode(key.export()));
    ```
=== "Go"
    ```go
    import (
        "encoding/hex"
        "fmt"
        "time"
    )

    // The key stops working after 7 days. Pass time.Time{} for a key that never expires.
    key, err := client.CreateSharingKey(ctx, "Project files for review", time.Now().Add(7*24*time.Hour))
    if err != nil {
        panic(err)
    }

    // Attach pinned objects. The recipient can read only what's attached.
    for _, obj := range objects {
        if err := client.ShareObject(ctx, key, obj); err != nil {
            panic(err)
        }
    }

    // The seed is the whole credential. Send it to the recipient.
    seed := key.Export()
    fmt.Println("Sharing key seed:", hex.EncodeToString(seed[:]))
    ```
=== "Python"
    ```python
    from datetime import datetime, timedelta, timezone

    # The key stops working after 7 days. Pass None for a key that never expires.
    key = await sdk.create_sharing_key(
        "Project files for review", datetime.now(timezone.utc) + timedelta(days=7)
    )

    # Attach pinned objects. The recipient can read only what's attached.
    for obj in objects:
        await sdk.share_object(key, obj)

    # The seed is the whole credential. Send it to the recipient.
    print("Sharing key seed:", key.seed().hex())
    ```
=== "Dart"
    ```dart
    import 'package:convert/convert.dart';

    // The key stops working after 7 days. Leave out expiresAt for a key that never expires.
    final key = await sdk.createSharingKey(
      description: 'Project files for review',
      expiresAt: DateTime.now().add(const Duration(days: 7)),
    );

    // Attach pinned objects. The recipient can read only what's attached.
    for (final obj in objects) {
      await sdk.shareObject(key: key, object: obj);
    }

    // The seed is the whole credential. Send it to the recipient.
    print('Sharing key seed: ${hex.encode(key.save())}');
    ```
=== "JavaScript (Node)"
    ```javascript
    // The key stops working after 7 days. Leave out the date for a key that never expires.
    const key = await sdk.createSharingKey(
      'Project files for review',
      new Date(Date.now() + 7 * 24 * 60 * 60 * 1000),
    )

    // Attach pinned objects. The recipient can read only what's attached.
    for (const obj of objects) {
      await sdk.shareObject(key, obj)
    }

    // The seed is the whole credential. Send it to the recipient.
    console.log('Sharing key seed:', key.seed().toString('hex'))
    ```
=== "JavaScript (Browser)"
    ```javascript
    // The key stops working after 7 days. Leave out the date for a key that never expires.
    const key = await sdk.createSharingKey(
      'Project files for review',
      new Date(Date.now() + 7 * 24 * 60 * 60 * 1000),
    )

    // Attach pinned objects. The recipient can read only what's attached.
    for (const obj of objects) {
      await sdk.shareObject(key, obj)
    }

    // Put the seed (already hex) and the indexer in the link's fragment.
    const params = new URLSearchParams({ share: key.seed(), indexer: 'https://sia.storage' })
    console.log('Share link:', `${location.origin}/shared#${params}`)
    ```

You don't need to store the seed. Each key is derived from your App Key, so [listing your keys](#list-your-sharing-keys) gives you every key back, ready to use.

Recipients see each object as it was when you attached it, metadata included. After you [update an object's metadata](./object-metadata.md#update-metadata-on-a-pinned-object), attach it again so recipients see the change.

## Send the seed to the recipient

How the seed reaches the recipient is up to your app. A web app can put the seed and the indexer URL in a link's fragment, the part after `#`, as the browser example does: `https://your-app.example/shared#share=<seed>&indexer=https%3A%2F%2Fsia.storage`. Browsers don't send the fragment to servers, so it stays out of server logs. It does stay in the recipient's address bar and browser history, and anyone who can see that history can read the shared objects. [create-sia-app](https://github.com/SiaFoundation/create-sia-app) builds its share links this way.

## Read the shared objects

The recipient connects with the indexer URL and the seed. `object_summaries()` lists the shared objects without their slabs, which is enough to show their IDs, sizes and metadata. To download one, fetch the full object by ID with `object()`. Through the sharing key, recipients can list and download, but they can't upload, pin or delete.

=== "Rust"
    ```rust
    use sia_storage::{DownloadOptions, SharedSdk};

    let mut seed = [0u8; 32];
    hex::decode_to_slice(seed_hex.trim(), &mut seed)?;

    // No account, App Key or approval needed.
    let shared = SharedSdk::connect("https://sia.storage", seed).await?;

    // List the shared objects without their slabs.
    let summaries = shared.object_summaries(None, Some(100)).await?;
    for summary in &summaries {
        println!("{}  {} bytes", summary.id, summary.size);
    }

    // Fetch the full object by ID to download it.
    if let Some(first) = summaries.first() {
        let obj = shared.object(&first.id).await?;
        let mut reader = shared.download(&obj, DownloadOptions::default())?;
        let mut bytes = Vec::new();
        tokio::io::copy(&mut reader, &mut bytes).await?;
        println!("Downloaded {} bytes", bytes.len());
    }
    ```
=== "Go"
    ```go
    import (
        "encoding/hex"
        "fmt"
        "io"

        "go.sia.tech/siastorage"
    )

    raw, err := hex.DecodeString(seedHex)
    if err != nil || len(raw) != 32 {
        panic("the seed must be 64 hex characters")
    }

    // No account, App Key or approval needed.
    shared, err := siastorage.ConnectShared(ctx, "https://sia.storage", [32]byte(raw))
    if err != nil {
        panic(err)
    }
    defer shared.Close()

    // List the shared objects without their slabs.
    summaries, err := shared.ObjectSummaries(ctx, 0, 100)
    if err != nil {
        panic(err)
    }
    for _, summary := range summaries {
        fmt.Printf("%s  %d bytes\n", summary.ID, summary.Size)
    }

    // Fetch the full object by ID to download it.
    if len(summaries) > 0 {
        obj, err := shared.Object(ctx, summaries[0].ID)
        if err != nil {
            panic(err)
        }

        rc, err := shared.Download(ctx, obj)
        if err != nil {
            panic(err)
        }
        defer rc.Close()

        data, err := io.ReadAll(rc)
        if err != nil {
            panic(err)
        }
        fmt.Println("Downloaded", len(data), "bytes")
    }
    ```
=== "Python"
    ```python
    from sia_storage import SharedSdk

    # No account, App Key or approval needed.
    shared = await SharedSdk.connect("https://sia.storage", bytes.fromhex(seed_hex))

    # List the shared objects without their slabs.
    summaries = await shared.object_summaries(0, 100)
    for summary in summaries:
        print(summary.id, summary.size, "bytes")

    # Fetch the full object by ID to download it.
    if summaries:
        obj = await shared.object(summaries[0].id)
        async with shared.download(obj) as d:
            data = await d.read_all()
        print("Downloaded", len(data), "bytes")
    ```
=== "Dart"
    ```dart
    import 'package:convert/convert.dart';
    import 'package:sia_storage/sia_storage.dart';

    // No account, App Key or approval needed.
    final shared = await Sia.sharedSdk(
      indexerUrl: 'https://sia.storage',
      sharingKey: hex.decode(seedHex),
    );

    // List the shared objects without their slabs.
    final summaries = await shared.objectSummaries(limit: BigInt.from(100));
    for (final summary in summaries) {
      print('${summary.id}  ${summary.size} bytes');
    }

    // Fetch the full object by ID to download it.
    if (summaries.isNotEmpty) {
      final obj = await shared.object(key: summaries.first.id);
      final dl = shared.download(object: obj);
      var size = 0;
      await for (final chunk in dl.data) {
        size += chunk.length;
      }
      print('Downloaded $size bytes');
    }
    ```
=== "JavaScript (Node)"
    ```javascript
    import { SharedSdk } from '@siafoundation/sia-storage'

    // No account, App Key or approval needed.
    const shared = await SharedSdk.connect('https://sia.storage', Buffer.from(seedHex, 'hex'))

    // List the shared objects without their slabs.
    const summaries = await shared.objectSummaries(0, 100)
    for (const summary of summaries) {
      console.log(`${summary.id}  ${summary.size} bytes`)
    }

    // Fetch the full object by ID to download it.
    if (summaries.length > 0) {
      const obj = await shared.object(summaries[0].id)
      const data = await new Response(shared.download(obj)).arrayBuffer()
      console.log('Downloaded', data.byteLength, 'bytes')
    }
    ```
=== "JavaScript (Browser)"
    ```javascript
    import { SharedSdk, initSia } from '@siafoundation/sia-storage'

    await initSia()

    // Read the seed and the indexer from the link's fragment.
    const params = new URLSearchParams(location.hash.slice(1))
    const seed = params.get('share')
    const indexerUrl = params.get('indexer')
    if (!seed || !indexerUrl) {
      throw new Error('This link has no sharing key.')
    }

    // No account, App Key or approval needed.
    const shared = await SharedSdk.connect(indexerUrl, seed)

    // List the shared objects without their slabs.
    const summaries = await shared.objectSummaries(0, 100)
    for (const summary of summaries) {
      console.log(`${summary.id}  ${summary.size} bytes`)
    }

    // Fetch the full object by ID to download it.
    if (summaries.length > 0) {
      const obj = await shared.object(summaries[0].id)
      const data = await new Response(shared.download(obj)).arrayBuffer()
      console.log('Downloaded', data.byteLength, 'bytes')
    }
    ```

These examples read the first 100 objects. A page holds at most 500; pass an offset to read the next one.

## List your sharing keys

`sharing_keys()` lists your account's keys, newest first. Each record holds the key itself, its description, and stats: how many objects are attached, their total size, and when the key expires. Keys that have expired aren't listed. `sharing_key(key)` fetches the current stats for one key.

=== "Rust"
    ```rust
    let records = sdk.sharing_keys(None, Some(100)).await?;
    for record in &records {
        let expires = match record.stats.expires_at {
            Some(t) => t.to_rfc3339(),
            None => "never".to_string(),
        };
        println!(
            "{}: {} objects, {} bytes, expires {}",
            record.description, record.stats.object_count, record.stats.object_size, expires
        );
    }

    // Fetch the current stats for one key.
    let record = sdk.sharing_key(&key).await?;
    println!("{} objects attached", record.stats.object_count);
    ```
=== "Go"
    ```go
    records, err := client.SharingKeys(ctx, 0, 100)
    if err != nil {
        panic(err)
    }
    for _, record := range records {
        expires := "never"
        if !record.Stats.ExpiresAt.IsZero() {
            expires = record.Stats.ExpiresAt.Format(time.RFC3339)
        }
        fmt.Printf("%s: %d objects, %d bytes, expires %s\n",
            record.Description, record.Stats.ObjectCount, record.Stats.ObjectSize, expires)
    }

    // Fetch the current stats for one key.
    info, err := client.SharingKey(ctx, key)
    if err != nil {
        panic(err)
    }
    fmt.Println(info.Stats.ObjectCount, "objects attached")
    ```
=== "Python"
    ```python
    records = await sdk.sharing_keys(0, 100)
    for record in records:
        stats = record.stats
        expires = stats.expires_at.isoformat() if stats.expires_at else "never"
        print(f"{record.description}: {stats.object_count} objects, "
              f"{stats.object_size} bytes, expires {expires}")

    # Fetch the current stats for one key.
    record = await sdk.sharing_key(key)
    print(record.stats.object_count, "objects attached")
    ```
=== "Dart"
    ```dart
    final records = await sdk.sharingKeys(limit: BigInt.from(100));
    for (final record in records) {
      final stats = record.stats;
      print('${record.description}: ${stats.objectCount} objects, '
          '${stats.objectSize} bytes, expires ${stats.expiresAt ?? 'never'}');
    }

    // Fetch the current stats for one key.
    final record = await sdk.sharingKey(key: key);
    print('${record.stats.objectCount} objects attached');
    ```
=== "JavaScript (Node)"
    ```javascript
    const records = await sdk.sharingKeys(0, 100)
    for (const record of records) {
      const { stats } = record
      const expires = stats.expiresAt ? stats.expiresAt.toISOString() : 'never'
      console.log(
        `${record.description}: ${stats.objectCount} objects, ${stats.objectSize} bytes, expires ${expires}`,
      )
    }

    // Fetch the current stats for one key.
    const record = await sdk.sharingKey(key)
    console.log(`${record.stats.objectCount} objects attached`)
    ```
=== "JavaScript (Browser)"
    ```javascript
    const records = await sdk.sharingKeys(0, 100)
    for (const record of records) {
      const { stats } = record
      const expires = stats.expiresAt ? stats.expiresAt.toISOString() : 'never'
      console.log(
        `${record.description}: ${stats.objectCount} objects, ${stats.objectSize} bytes, expires ${expires}`,
      )
    }

    // Fetch the current stats for one key.
    const record = await sdk.sharingKey(key)
    console.log(`${record.stats.objectCount} objects attached`)
    ```

## Stop sharing

Detach one object with `unshare_object()`, or revoke the whole key with `revoke_sharing_key()`, which deletes the key and detaches every object at once. Neither call deletes the objects from your account. Deleting an object, on the other hand, detaches it from every key.

Detaching only removes an object from what the recipient can list and fetch. A recipient who already fetched it can keep downloading it for as long as the key works, because the key's download access isn't tied to particular objects. To take back access to an object, revoke the key and attach whatever should stay shared to a new key. Revoking doesn't reach an object the recipient already pinned into an account of their own.

=== "Rust"
    ```rust
    // Detach one object. The key still grants access to everything else attached to it.
    sdk.unshare_object(&key, &object_id).await?;

    // Or revoke the key, which detaches every object at once.
    sdk.revoke_sharing_key(&key).await?;
    ```
=== "Go"
    ```go
    // Detach one object. The key still grants access to everything else attached to it.
    if err := client.UnshareObject(ctx, key, objectID); err != nil {
        panic(err)
    }

    // Or revoke the key, which detaches every object at once.
    if err := client.RevokeSharingKey(ctx, key); err != nil {
        panic(err)
    }
    ```
=== "Python"
    ```python
    # Detach one object. The key still grants access to everything else attached to it.
    await sdk.unshare_object(key, object_id)

    # Or revoke the key, which detaches every object at once.
    await sdk.revoke_sharing_key(key)
    ```
=== "Dart"
    ```dart
    // Detach one object. The key still grants access to everything else attached to it.
    await sdk.unshareObject(key: key, objectId: objectId);

    // Or revoke the key, which detaches every object at once.
    await sdk.revokeSharingKey(key: key);
    ```
=== "JavaScript (Node)"
    ```javascript
    // Detach one object. The key still grants access to everything else attached to it.
    await sdk.unshareObject(key, objectId)

    // Or revoke the key, which detaches every object at once.
    await sdk.revokeSharingKey(key)
    ```
=== "JavaScript (Browser)"
    ```javascript
    // Detach one object. The key still grants access to everything else attached to it.
    await sdk.unshareObject(key, objectId)

    // Or revoke the key, which detaches every object at once.
    await sdk.revokeSharingKey(key)
    ```

> [!NOTE]
> A download that's already running can keep reading for up to five minutes after you revoke the key, because the account tokens it holds stay valid until they expire. New requests with the key fail right away.
