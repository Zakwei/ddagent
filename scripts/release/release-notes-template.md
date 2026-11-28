<!--
  GitHub draft-release body template — the server-release workflow
  (.github/workflows/server-release.yml) passes this file to
  `gh release create --notes-file`, so every draft release created on a tag
  starts with this body.

  AGENTS.md requires per-language release notes split by
  `<!-- lang:<code> -->` markers — the Flutter Settings → About changelog
  renders only the section matching the active UI language, `en` is the
  fallback. All 12 UI locales are below.
-->
<!-- lang:en -->
### Signed Windows app
- **The Windows app and its installer are now digitally signed** with the DDnet Dawid Wasiczek company certificate. Windows and SmartScreen show a verified publisher instead of "Unknown publisher". Nothing else changes.
<!-- lang:pl -->
### Podpisana aplikacja Windows
- **Aplikacja i instalator dla Windows są teraz podpisane cyfrowo** certyfikatem firmy DDnet Dawid Wasiczek. Windows i SmartScreen pokazują zweryfikowanego wydawcę zamiast „Nieznany wydawca”. Poza tym bez zmian.
<!-- lang:de -->
### Signierte Windows-App
- **Die Windows-App und ihr Installer sind jetzt digital signiert**, mit dem Firmenzertifikat von DDnet Dawid Wasiczek. Windows und SmartScreen zeigen einen verifizierten Herausgeber statt „Unbekannter Herausgeber“. Sonst ändert sich nichts.
<!-- lang:es -->
### App de Windows firmada
- **La app de Windows y su instalador ahora están firmados digitalmente** con el certificado de empresa de DDnet Dawid Wasiczek. Windows y SmartScreen muestran un editor verificado en lugar de «Editor desconocido». No hay más cambios.
<!-- lang:fr -->
### Application Windows signée
- **L'application Windows et son installateur sont désormais signés numériquement** avec le certificat d'entreprise de DDnet Dawid Wasiczek. Windows et SmartScreen affichent un éditeur vérifié au lieu de « Éditeur inconnu ». Rien d'autre ne change.
<!-- lang:it -->
### App Windows firmata
- **L'app Windows e il suo programma di installazione ora sono firmati digitalmente** con il certificato aziendale di DDnet Dawid Wasiczek. Windows e SmartScreen mostrano un editore verificato invece di «Autore sconosciuto». Nient'altro cambia.
<!-- lang:ja -->
### 署名済みの Windows アプリ
- **Windows アプリとインストーラーに DDnet Dawid Wasiczek の企業証明書によるデジタル署名が付きました。** Windows と SmartScreen には「不明な発行元」ではなく、確認済みの発行元が表示されます。その他の変更はありません。
<!-- lang:ko -->
### 서명된 Windows 앱
- **Windows 앱과 설치 프로그램이 이제 DDnet Dawid Wasiczek 회사 인증서로 디지털 서명됩니다.** Windows와 SmartScreen에 "알 수 없는 게시자" 대신 확인된 게시자가 표시됩니다. 그 밖의 변경 사항은 없습니다.
<!-- lang:ru -->
### Подписанное приложение для Windows
- **Приложение для Windows и его установщик теперь подписаны цифровой подписью** с сертификатом компании DDnet Dawid Wasiczek. Windows и SmartScreen показывают проверенного издателя вместо «Неизвестный издатель». Больше ничего не меняется.
<!-- lang:tr -->
### İmzalı Windows uygulaması
- **Windows uygulaması ve yükleyicisi artık DDnet Dawid Wasiczek şirket sertifikasıyla dijital olarak imzalı.** Windows ve SmartScreen, "Bilinmeyen yayımcı" yerine doğrulanmış yayımcıyı gösterir. Başka bir değişiklik yok.
<!-- lang:zh-CN -->
### 已签名的 Windows 应用
- **Windows 应用及其安装程序现已使用 DDnet Dawid Wasiczek 公司证书进行数字签名。** Windows 和 SmartScreen 会显示经过验证的发布者，而不是“未知发布者”。其他方面没有变化。
<!-- lang:zh-TW -->
### 已簽署的 Windows 應用程式
- **Windows 應用程式及其安裝程式現已使用 DDnet Dawid Wasiczek 公司憑證進行數位簽署。** Windows 與 SmartScreen 會顯示已驗證的發行者，而不是「未知的發行者」。其他部分沒有變更。
