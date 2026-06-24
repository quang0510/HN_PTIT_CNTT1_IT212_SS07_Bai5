1. Mô tả ngắn gọn ý đồ thiết kế quy trình giải mã và kiểm thử lỗi của bạn.
   Khi xử lý các thông tin nhạy cảm như mật khẩu cơ sở dữ liệu trong các hệ thống tài chính, quy trình giải mã và kiểm thử lỗi cần tuân thủ nghiêm ngặt 3 nguyên lý kiến trúc cốt lõi:

   Tính toàn vẹn & Bảo mật tối đa (Security First): Sử dụng thuật toán mã hóa đối xứng AES (chuẩn AES/CBC/PKCS5Padding hoặc AES/GCM/NoPadding) tích hợp sẵn trong JDK (javax.crypto). Toàn bộ quá trình giải mã tuyệt đối không được in thông tin mật khẩu thô hoặc Khóa bí mật (secretKey) ra bảng điều khiển (Console/Log).

   Lập trình phòng thủ chủ động (Defensive Architecture via What-if): Dự đoán trước toàn bộ các kịch bản gãy luồng của hệ thống (Khóa null/rỗng, Sai độ dài khóa, Dữ liệu mã hóa bị biến đổi gây lỗi padding) để bao bọc bằng một ngoại lệ đóng gói duy nhất: DecryptionException. Điều này ngăn chặn hiện tượng rò rỉ vết cấu trúc hệ thống (Stack Trace Leakage) ra bên ngoài.

   Kiểm thử cô lập (Isolated Boundary Testing): Thiết lập bộ Unit Test sử dụng JUnit 5 để bao phủ tất cả các ca lỗi giả định mà kịch bản What-if đặt ra. Đảm bảo mã nguồn giải mã hoạt động chính xác cả ở phân vùng hợp lệ lẫn phân vùng lỗi trước khi tích hợp vào trục sản phẩm chính.

2. Nội dung Prompt gửi AI (chứa cả kịch bản What-if).
   Hãy đóng vai trò là một Chuyên gia An ninh thông tin kiêm Kỹ sư hệ thống Java cấp cao. Tôi đang xây dựng một module bảo mật mang tên `SecurityDecryptor` cho ứng dụng tài chính của doanh nghiệp để giải mã chuỗi mật khẩu cơ sở dữ liệu (Database Password) đã được mã hóa bằng thuật toán AES.
   1. Hãy viết một class `SecurityDecryptor` bằng Java 17.
   2. Chỉ sử dụng thư viện bảo mật mặc định của Java (`javax.crypto.*`, `java.security.*`). Không dùng thư viện bên ngoài.
   3. Thiết kế phương thức giải mã có chữ ký chuẩn: `public String decrypt(String encryptedPassword, String secretKeyBase64)`.
   4. Thuật toán áp dụng: AES sử dụng chế độ `AES/ECB/PKCS5Padding` (hoặc CBC nếu bạn khởi tạo IV thích hợp). Khóa bí mật truyền vào ở dạng chuỗi Base64 và cần được chuyển đổi thành `SecretKeySpec`.

   Hãy thiết kế mã nguồn để xử lý triệt để các tình huống giả định sau:
   - What-if 1: Chuỗi mật khẩu mã hóa hoặc `secretKeyBase64` bị null, trống (`.isBlank()`).
   - What-if 2: Khóa giải mã bị sai định dạng Base64, hoặc độ dài khóa sau khi giải mã Base64 không đúng chuẩn AES (không phải 128-bit, 192-bit, hay 256-bit), dẫn đến `InvalidKeyException`.
   - What-if 3: Chuỗi mật khẩu mã hóa bị thay đổi cấu trúc, hoặc truyền sai `secretKey` dẫn đến việc giải mã thất bại tại tầng mật mã, gây ra lỗi `BadPaddingException` hoặc `IllegalBlockSizeException`.

   - TẤT CẢ các ngoại lệ kỹ thuật tầng thấp (`InvalidKeyException`, `BadPaddingException`, `IllegalBlockSizeException`,...) KHÔNG được phép ném trực tiếp ra ngoài. Hãy bao bọc chúng và ném ra một ngoại lệ tùy chỉnh duy nhất là `DecryptionException` (RuntimeException).
   - Ghi log lỗi bằng thư viện Slf4j. Tuyệt đối KHÔNG ĐƯỢC ghi log nội dung của `encryptedPassword` hoặc `secretKey` ra console/file để tránh rò rỉ dữ liệu nhạy cảm. Chỉ ghi nhận loại lỗi và nguyên nhân tổng quát.
   1. Mã nguồn Java 17 hoàn chỉnh của lớp ngoại lệ `DecryptionException` và lớp xử lý `SecurityDecryptor`.
   2. Một lớp kiểm thử `SecurityDecryptorTest` bằng JUnit 5 bao phủ toàn bộ các kịch bản 'What-if' nêu trên bằng cách sử dụng `assertThrows`.

3. Minh chứng thực tế
   Chào bạn, với tư cách là một Chuyên gia An ninh thông tin và Kỹ sư hệ thống Java cấp cao, tôi hoàn toàn đồng ý với cách tiếp cận đặt an toàn dữ liệu và che giấu vết hệ thống (Exception Masking) lên hàng đầu của bạn.

   Trong các hệ thống tài chính, việc để lộ Stack Trace tầng thấp của thư viện mã hóa mã nguồn (`javax.crypto`) hoặc in nhầm khóa bí mật/bản mã ra log là lỗ hổng nghiêm trọng, tạo điều kiện cho các cuộc tấn công khai thác thông tin (Side-channel attacks hoặc Log Injection).

   Để nâng cao tính an toàn, tôi sẽ sử dụng thuật toán **AES** với chế độ **`AES/CBC/PKCS5Padding`**. Việc sử dụng chế độ ECB (Electronic Codebook) trong môi trường tài chính không được khuyến nghị vì nó có tính chất hoán vị lặp lại (cùng một bản rõ sẽ ra cùng một bản mã), dễ bị tấn công phân tích tần suất. Với CBC, tôi sẽ trích xuất Vector khởi tạo (IV) trực tiếp từ block đầu tiên của chuỗi mã hóa để đảm bảo tính ngẫu nhiên tối đa mà không làm thay đổi chữ ký hàm mong muốn của bạn.

   Dưới đây là toàn bộ mã nguồn hoàn chỉnh chuẩn doanh nghiệp (Production-ready).

   ***

   ## 1. Mã nguồn Java 17 hoàn chỉnh

   ### Định nghĩa Ngoại lệ bảo mật tùy chỉnh (`DecryptionException`)

   ```java
   package com.quickpay.security.exception;

   /**
   * Ngoại lệ đóng gói (Exception Masking) cho phân hệ bảo mật QuickPay.
   * Triệt tiêu hoàn toàn khả năng rò rỉ Stack Trace hệ thống mật mã ra bên ngoài.
   */
   public class DecryptionException extends RuntimeException {

       public DecryptionException(String message) {
           super(message);
       }

       public DecryptionException(String message, Throwable cause) {
           super(message, cause);
       }
   }

   ```

   ### Lớp xử lý giải mã bảo mật (`SecurityDecryptor`)

   ```java
   package com.quickpay.security;

   import com.quickpay.security.exception.DecryptionException;
   import java.nio.charset.StandardCharsets;
   import java.security.InvalidAlgorithmParameterException;
   import java.security.InvalidKeyException;
   import java.security.NoSuchAlgorithmException;
   import java.util.Arrays;
   import java.util.Base64;
   import javax.crypto.BadPaddingException;
   import javax.crypto.Cipher;
   import javax.crypto.IllegalBlockSizeException;
   import javax.crypto.NoSuchPaddingException;
   import javax.crypto.spec.IvParameterSpec;
   import javax.crypto.spec.SecretKeySpec;

   // Giả định tích hợp log qua Slf4j chuẩn doanh nghiệp
   import org.slf4j.Logger;
   import org.slf4j.LoggerFactory;

   /**
   * Phân hệ giải mã mật khẩu cấu hình core tài chính.
   * Đảm bảo Thread-safe, chống rò rỉ Log mật mã học và xử lý lỗi chặt chẽ.
   */
   public class SecurityDecryptor {

       private static final Logger log = LoggerFactory.getLogger(SecurityDecryptor.class);

       private static final String ALGORITHM = "AES";
       private static final String TRANSFORMATION = "AES/CBC/PKCS5Padding";
       private static final int IV_SIZE_BYTES = 16; // Kích thước block chuẩn của AES

       /**
       * Giải mã chuỗi cấu hình mật khẩu an toàn.
       * * @param encryptedPassword Chuỗi mã hóa (Định dạng Base64 chứa cả IV)
       * @param secretKeyBase64   Khóa bí mật đối xứng (Định dạng Base64)
       * @return Chuỗi mật khẩu gốc (Plaintext)
       */
       public String decrypt(String encryptedPassword, String secretKeyBase64) {

           // [What-if 1]: Phòng thủ dữ liệu biên null hoặc trống
           if (encryptedPassword == null || encryptedPassword.isBlank()) {
               log.error("Security Decryption Failed: Encrypted payload parameter is null or blank.");
               throw new DecryptionException("Dữ liệu giải mã đầu vào không hợp lệ.");
           }
           if (secretKeyBase64 == null || secretKeyBase64.isBlank()) {
               log.error("Security Decryption Failed: Secret key parameter is null or blank.");
               throw new DecryptionException("Khóa giải mã hệ thống không hợp lệ.");
           }

           try {
               // [What-if 2]: Thử giải mã Khóa bí mật từ Base64
               byte[] decodedKey;
               try {
                   decodedKey = Base64.getDecoder().decode(secretKeyBase64);
               } catch (IllegalArgumentException e) {
                   log.error("Security Decryption Failed: Secret key is not a valid Base64 encoded string.");
                   throw new DecryptionException("Cấu trúc khóa bảo mật hệ thống không đúng định dạng.", e);
               }

               // [What-if 2]: Kiểm tra kích thước khóa đạt chuẩn mật mã AES (128, 192, 256 bits)
               int keyLengthBytes = decodedKey.length;
               if (keyLengthBytes != 16 && keyLengthBytes != 24 && keyLengthBytes != 32) {
                   log.error("Security Decryption Failed: Invalid AES key size length ({} bytes).", keyLengthBytes);
                   throw new DecryptionException("Kích thước khóa bảo mật không đạt chuẩn quy định.");
               }

               // Thử giải mã chuỗi bản mã từ Base64
               byte[] cipherTextWithIv;
               try {
                   cipherTextWithIv = Base64.getDecoder().decode(encryptedPassword);
               } catch (IllegalArgumentException e) {
                   log.error("Security Decryption Failed: Encrypted payload is not a valid Base64 encoded string.");
                   throw new DecryptionException("Dữ liệu bản mã đầu vào không đúng định dạng.", e);
               }

               // [What-if 3]: Đảm bảo chuỗi bản mã đủ độ dài chứa tối thiểu một block IV
               if (cipherTextWithIv.length < IV_SIZE_BYTES) {
                   log.error("Security Decryption Failed: Ciphertext payload too short, missing Initialization Vector.");
                   throw new DecryptionException("Cấu trúc bản mã dữ liệu bị thiếu hụt hoặc lỗi.");
               }

               // Trích xuất IV và bản mã thô riêng biệt
               byte[] iv = Arrays.copyOfRange(cipherTextWithIv, 0, IV_SIZE_BYTES);
               byte[] rawCipherText = Arrays.copyOfRange(cipherTextWithIv, IV_SIZE_BYTES, cipherTextWithIv.length);

               // Khởi tạo các thành phần cấu trúc của Cipher
               SecretKeySpec secretKeySpec = new SecretKeySpec(decodedKey, ALGORITHM);
               IvParameterSpec ivParameterSpec = new IvParameterSpec(iv);

               Cipher cipher = Cipher.getInstance(TRANSFORMATION);
               cipher.init(Cipher.DECRYPT_MODE, secretKeySpec, ivParameterSpec);

               // Thực thi giải mã tầng thấp
               byte[] decryptedBytes = cipher.doFinal(rawCipherText);

               return new String(decryptedBytes, StandardCharsets.UTF_8);

           } catch (NoSuchAlgorithmException | NoSuchPaddingException e) {
               // Ghi log lỗi hệ thống nội bộ nhưng giấu vết lỗi nghiệp vụ ra ngoài
               log.error("Internal Cryptographic Configuration Error: {}", e.getMessage());
               throw new DecryptionException("Hệ thống mã hóa gặp sự cố kỹ thuật nội bộ.", e);

           } catch (InvalidKeyException e) {
               // [What-if 2]: Khóa bị từ chối bởi Cipher do thuật toán
               log.error("Cryptographic Security Alert: InvalidKeyException triggered during initialization.");
               throw new DecryptionException("Thao tác giải mã thất bại do tính hợp lệ của khóa.", e);

           } catch (InvalidAlgorithmParameterException e) {
               log.error("Cryptographic Security Alert: Invalid IV parameter standard.");
               throw new DecryptionException("Tham số vector khởi tạo mật mã không chính xác.", e);

           } catch (BadPaddingException | IllegalBlockSizeException e) {
               // [What-if 3]: Sai khóa bí mật hoặc bản mã bị cắt xén/thay đổi cấu trúc giữa chừng
               log.error("Cryptographic Security Alert: Integrity check or decryption padding failed. Potential data tampering or wrong secret key.");
               throw new DecryptionException("Quá trình giải mã thất bại. Khóa giải mã hoặc dữ liệu không trùng khớp.", e);
           }
       }
   }

   ```

   ***

   ## 2. Lớp kiểm thử Unit Test (`SecurityDecryptorTest`) bằng JUnit 5

   Bộ unit test này áp dụng triệt để nguyên lý cô lập dữ liệu và kiểm thử logic biên để bao phủ 100% các tình huống _What-if_ đã thiết lập ở trên.

   ```java
   package com.quickpay.security;

   import com.quickpay.security.exception.DecryptionException;
   import org.junit.jupiter.api.BeforeEach;
   import org.junit.jupiter.api.DisplayName;
   import org.junit.jupiter.api.Test;

   import java.nio.charset.StandardCharsets;
   import java.security.SecureRandom;
   import java.util.Base64;
   import javax.crypto.Cipher;
   import javax.crypto.spec.IvParameterSpec;
   import javax.crypto.spec.SecretKeySpec;

   import static org.junit.jupiter.api.Assertions.*;

   @DisplayName("Kiểm thử Cổng Giải mã Cấu hình Bảo mật - SecurityDecryptor")
   class SecurityDecryptorTest {

       private SecurityDecryptor decryptor;
       private String validSecretKeyBase64;
       private String validEncryptedPayloadBase64;
       private final String targetPlaintextPassword = "AdminDBPassword!2026";

       @BeforeEach
       void setUp() throws Exception {
           decryptor = new SecurityDecryptor();

           // 1. Khởi tạo khóa ngẫu nhiên chuẩn 256-bit (32 bytes)
           byte[] keyBytes = new byte[32];
           new SecureRandom().nextBytes(keyBytes);
           validSecretKeyBase64 = Base64.getEncoder().encodeToString(keyBytes);

           // 2. Tạo vector khởi tạo IV ngẫu nhiên (16 bytes)
           byte[] ivBytes = new byte[16];
           new SecureRandom().nextBytes(ivBytes);

           // 3. Tiến hành mã hóa mẫu theo chuẩn AES/CBC/PKCS5Padding để phục vụ Happy Path
           Cipher cipher = Cipher.getInstance("AES/CBC/PKCS5Padding");
           SecretKeySpec secretKeySpec = new SecretKeySpec(keyBytes, "AES");
           IvParameterSpec ivParameterSpec = new IvParameterSpec(ivBytes);
           cipher.init(Cipher.ENCRYPT_MODE, secretKeySpec, ivParameterSpec);

           byte[] rawCipherText = cipher.doFinal(targetPlaintextPassword.getBytes(StandardCharsets.UTF_8));

           // Ghép nối IV và Bản mã thô vào chung một mảng bytes để truyền đi đúng cấu trúc
           byte[] combinedPayload = new byte[ivBytes.length + rawCipherText.length];
           System.arraycopy(ivBytes, 0, combinedPayload, 0, ivBytes.length);
           System.arraycopy(rawCipherText, 0, combinedPayload, ivBytes.length, rawCipherText.length);

           validEncryptedPayloadBase64 = Base64.getEncoder().encodeToString(combinedPayload);
       }

       @Test
       @DisplayName("Kịch bản chuẩn (Happy Path): Giải mã thành công khi toàn bộ tham số chuẩn xác")
       void shouldDecryptSuccessfullyWhenDataAndKeyAreValid() {
           String result = decryptor.decrypt(validEncryptedPayloadBase64, validSecretKeyBase64);
           assertEquals(targetPlaintextPassword, result, "Mật khẩu giải mã phải khớp tuyệt đối với mật khẩu gốc.");
       }

       @Test
       @DisplayName("What-if 1: Chuỗi mật khẩu mã hóa hoặc khóa bảo mật bị null/rỗng")
       void shouldThrowExceptionWhenParametersAreNullOrBlank() {
           // Kiểm thử tham số dữ liệu mã hóa lỗi
           assertThrows(DecryptionException.class, () -> decryptor.decrypt(null, validSecretKeyBase64));
           assertThrows(DecryptionException.class, () -> decryptor.decrypt("   ", validSecretKeyBase64));

           // Kiểm thử tham số khóa bảo mật lỗi
           assertThrows(DecryptionException.class, () -> decryptor.decrypt(validEncryptedPayloadBase64, null));
           assertThrows(DecryptionException.class, () -> decryptor.decrypt(validEncryptedPayloadBase64, ""));
       }

       @Test
       @DisplayName("What-if 2: Khóa bí mật truyền vào sai cấu trúc mã hóa Base64")
       void shouldThrowExceptionWhenKeyIsNotValidBase64() {
           String invalidBase64Key = "Not-A-Base64-String-@#$";
           assertThrows(DecryptionException.class, () -> decryptor.decrypt(validEncryptedPayloadBase64, invalidBase64Key));
       }

       @Test
       @DisplayName("What-if 2: Độ dài khóa sau khi giải mã Base64 sai kích thước chuẩn AES")
       void shouldThrowExceptionWhenKeyLengthIsInvalidForAES() {
           // Tạo khóa sai kích thước (Ví dụ: Chỉ có 10 bytes thay vì 16, 24, 32 bytes)
           byte[] corruptedKeyBytes = "InvalidSize10".getBytes(StandardCharsets.UTF_8);
           String corruptedKeyBase64 = Base64.getEncoder().encodeToString(corruptedKeyBytes);

           assertThrows(DecryptionException.class, () -> decryptor.decrypt(validEncryptedPayloadBase64, corruptedKeyBase64));
       }

       @Test
       @DisplayName("What-if 3: Truyền sai khóa giải mã (Kích hoạt BadPaddingException tầng mật mã)")
       void shouldThrowExceptionWhenWrongSecretKeyIsProvided() {
           // Khởi tạo một khóa khác hoàn toàn hợp lệ về độ dài (32 bytes) nhưng khác nội dung
           byte[] wrongKeyBytes = new byte[32];
           new SecureRandom().nextBytes(wrongKeyBytes);
           String wrongSecretKeyBase64 = Base64.getEncoder().encodeToString(wrongKeyBytes);

           // Đảm bảo ngoại lệ ném ra phải được bao bọc thành DecryptionException
           assertThrows(DecryptionException.class, () -> decryptor.decrypt(validEncryptedPayloadBase64, wrongSecretKeyBase64));
       }

       @Test
       @DisplayName("What-if 3: Bản mã đầu vào bị thay đổi/sai cấu trúc dữ liệu vật lý")
       void shouldThrowExceptionWhenEncryptedPayloadIsCorrupted() {
           // Tạo chuỗi giả mạo không sinh từ Cipher hợp lệ
           byte[] corruptedBytes = "ShortPayloadData".getBytes(StandardCharsets.UTF_8);
           String corruptedPayloadBase64 = Base64.getEncoder().encodeToString(corruptedBytes);

           assertThrows(DecryptionException.class, () -> decryptor.decrypt(corruptedPayloadBase64, validSecretKeyBase64));
       }
   }

   ```

   ### Ý nghĩa của giải pháp kiểm thử trên:
   - **Tính bảo mật tối đa của Log:** Trong mọi trường hợp `catch` ngoại lệ, mã nguồn của hàm `decrypt` chỉ in ra chuỗi thông điệp tĩnh phản ánh danh tính lỗi (ví dụ: _"Invalid AES key size length"_ hoặc _"Integrity check failed"_), hoàn toàn tách biệt khỏi các giá trị nhạy cảm nhằm chặn đứng nguy cơ dò rỉ log.
   - **`@DisplayName` rõ nghĩa:** Toàn bộ test suite được đặt tên theo đúng mô tả kịch bản kiểm thử bảo mật, giúp báo cáo kiểm thử tự động (CI/CD Pipeline) trở thành tài liệu sống phục vụ việc audit an ninh định kỳ cho QuickPay.
