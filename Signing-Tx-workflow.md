The following diagram shows the workflow of signing a Tx.

1. App will prepare the prepare the Tx in form of **raw payload**.
2. App present this **raw payload** as a **QR code** for **Signer** to scan
3. Signer (which has the private key) signs the **raw payload** to generate a valid **signature**
4. Signer presents this **Signature** in form of **QR** code.
5. App scans the **Signature** **QR code** to get the **raw payload** + **Signature**
6. App constructs valid **Tx** and submit it to **Remote**

![Signing Tx](https://mermaid.ink/img/eyJjb2RlIjoic2VxdWVuY2VEaWFncmFtXG4gICAgYXV0b251bWJlclxuICAgIHBhcnRpY2lwYW50IEcgYXMgR292ZXJuYW5jZSBBcHBcbiAgICBwYXJ0aWNpcGFudCBQIGFzIFBhcml0eSBTaWduZXJcbiAgICBwYXJ0aWNpcGFudCBSIGFzIFJlbW90ZVxuICAgIEctKVA6IHByZXBhcmUgcmF3IHBheWxvYWQgYXMgUVJcbiAgICBOb3RlIG92ZXIgRyxQOiBkYXRhIHRyYW5zbWl0dGVkIHZpYSBjYW1lcmEgc2Nhbm5pbmdcbiAgICBQLS0pRzogVmFsaWQgc2lnbmF0dXJlXG4gICAgRy0pUjogc3VibWl0IHR4IChyYXcgcGF5bG9hZCArIHNpZ25hdHVyZSlcbiAgICBhbHQgc3VjY2Vzc1xuICAgICAgICBSLS0pRzogU2hvdyBzdWNjZXNzXG4gICAgZWxzZSBlcnJvclxuICAgICAgICBSLS0pRzogU2hvdyBlcnJvclxuICAgIGVuZFxuIiwibWVybWFpZCI6eyJ0aGVtZSI6ImRlZmF1bHQifSwidXBkYXRlRWRpdG9yIjpmYWxzZSwiYXV0b1N5bmMiOnRydWUsInVwZGF0ZURpYWdyYW0iOmZhbHNlfQ)