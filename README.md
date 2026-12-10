# CesAI Chat

## Türkçe

CesAI, kullanıcıların sohbet oluşturup yapay zekâ destekli bir sohbet API'siyle konuşabildiği React tabanlı bir web arayüzüdür. Kimlik doğrulama ve konuşma geçmişi Firebase servisleriyle yönetilir. Çalışması için Firebase yapılandırması ve kullanılan sohbet API'sinin ayrıca ayarlanması gerekir.

### Geliştirme

Node.js ve npm ile:

```bash
npm ci
npm start
```

Üretim derlemesi için `npm run build` komutunu kullanın. Gerekli servis değerlerini yerel ortamda yapılandırın; kimlik bilgilerini kaynak koda veya depoya eklemeyin.

## English

CesAI is a React web interface where users can create conversations and chat through an AI-backed chat API. Firebase services are used for authentication and conversation history. A Firebase configuration and the chat API must be configured separately.

### Development

With Node.js and npm:

```bash
npm ci
npm start
```

Run `npm run build` for a production build. Configure required service values locally; do not put credentials in source code or the repository.