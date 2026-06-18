# IT212_Ss2_Ls5 - Sáng tạo quy trình AI Verifier

// Bối cảnh và ý đồ thiết kế

Trong bài này, em thiết kế quy trình làm việc gồm 2 bước cho tính năng kiểm tra mã vé của hệ thống GreenBus. Ý tưởng của em là không chỉ dùng AI để sinh code một lần rồi sử dụng ngay, mà cần có bước kiểm chứng độc lập để phát hiện lỗi logic tiềm ẩn.

Bước 1 dùng AI để sinh mã nguồn ban đầu cho lớp `TicketValidator`. Bước 2 dùng một prompt khác, yêu cầu AI đóng vai trò kỹ sư kiểm thử độc lập để rà soát lại code. Cách làm này giúp em hạn chế rủi ro hallucination, lỗi xử lý ngày tháng, lỗi null và các trường hợp biên trước khi đưa code vào sử dụng.

// Prompt sinh mã nguồn - Bước 1

```text
Bạn là một Java Backend Developer có kinh nghiệm.

Hãy viết một class Java tên là TicketValidator để kiểm tra tính hợp lệ của mã vé xe khách cho hệ thống GreenBus.

Quy tắc mã vé hợp lệ:
1. Mã vé không được null hoặc rỗng.
2. Mã vé phải bắt đầu bằng tiền tố "BUS-".
3. Sau tiền tố là mã tỉnh/thành phố gồm đúng 2 ký tự chữ in hoa, ví dụ HN, SG, DN.
4. Sau mã tỉnh là dấu gạch ngang "-".
5. Phần cuối là 6 chữ số biểu diễn ngày đi xe theo định dạng YYMMDD.
6. Ngày đi xe không được nằm trong quá khứ, phải lớn hơn hoặc bằng ngày hiện tại của hệ thống.
7. Cần chặn các lỗi biên như ngày 32 tháng 13, tháng không hợp lệ, chuỗi sai định dạng, chuỗi quá ngắn hoặc quá dài.

Yêu cầu:
- Viết code Java hoàn chỉnh.
- Có phương thức public static boolean isValidTicketCode(String ticketCode).
- Giải thích ngắn gọn logic xử lý sau khi viết code.
```

// Phản hồi AI ở bước 1

```text
Dưới đây là class TicketValidator dùng để kiểm tra mã vé theo định dạng BUS-XX-YYMMDD. Code sử dụng biểu thức chính quy để kiểm tra định dạng và SimpleDateFormat để phân tích ngày tháng. Nếu mã vé null, rỗng, sai định dạng hoặc ngày đi xe nằm trong quá khứ thì trả về false.
```

```java
import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.Date;

public class TicketValidator {

    public static boolean isValidTicketCode(String ticketCode) {

        if (ticketCode == null || ticketCode.trim().isEmpty()) {
            return false;
        }

        if (!ticketCode.matches("^BUS-[A-Z]{2}-\\d{6}$")) {
            return false;
        }

        String datePart = ticketCode.substring(7);

        SimpleDateFormat sdf = new SimpleDateFormat("yyMMdd");
        sdf.setLenient(false);

        try {
            Date travelDate = sdf.parse(datePart);
            Date currentDate = new Date();

            return !travelDate.before(currentDate);

        } catch (ParseException e) {
            return false;
        }
    }
}
```

// Prompt kiểm chứng độc lập - Bước 2

```text
Bạn là một kỹ sư kiểm thử và kiểm toán bảo mật độc lập.

Hãy rà soát đoạn code TicketValidator dưới đây như một bước AI Auditing.

Nhiệm vụ:
1. Kiểm tra code có lỗi logic tiềm ẩn nào không.
2. Đánh giá cách xử lý ngày tháng có an toàn không.
3. Kiểm tra nguy cơ lỗi khi chuyển giao năm mới hoặc so sánh ngày hiện tại.
4. Kiểm tra khả năng phát sinh NullPointerException hoặc lỗi substring.
5. Đề xuất phiên bản code tối ưu hơn nếu cần.
6. Ưu tiên sử dụng thư viện java.time.LocalDate hiện đại thay cho Date hoặc SimpleDateFormat.

Code cần kiểm chứng:

import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.Date;

public class TicketValidator {

    public static boolean isValidTicketCode(String ticketCode) {

        if (ticketCode == null || ticketCode.trim().isEmpty()) {
            return false;
        }

        if (!ticketCode.matches("^BUS-[A-Z]{2}-\\d{6}$")) {
            return false;
        }

        String datePart = ticketCode.substring(7);

        SimpleDateFormat sdf = new SimpleDateFormat("yyMMdd");
        sdf.setLenient(false);

        try {
            Date travelDate = sdf.parse(datePart);
            Date currentDate = new Date();

            return !travelDate.before(currentDate);

        } catch (ParseException e) {
            return false;
        }
    }
}
```

// Phản hồi AI kiểm duyệt ở bước 2

```text
Code ở bước 1 đã xử lý được định dạng cơ bản, nhưng vẫn có một số điểm cần cải thiện.

Các vấn đề phát hiện:

1. Việc sử dụng SimpleDateFormat và Date là cách cũ, dễ gây lỗi khi xử lý ngày tháng.
2. Khi parse YYMMDD sang Date, kết quả có cả thông tin thời gian. Nếu so sánh với new Date() ở thời điểm hiện tại, mã vé của ngày hôm nay có thể bị coi là quá khứ do thời gian mặc định của ngày parse là 00:00:00.
3. Điều này làm sai yêu cầu nghiệp vụ vì ngày đi xe hôm nay vẫn phải được chấp nhận.
4. Nên dùng java.time.LocalDate để chỉ so sánh ngày, không so sánh giờ phút giây.
5. Có thể dùng DateTimeFormatter với ResolverStyle.STRICT để chặn ngày không hợp lệ như 260232 hoặc 261332.
6. substring(7) hiện tại an toàn vì đã kiểm tra regex trước đó, nhưng vẫn nên giữ quy trình kiểm tra định dạng trước khi cắt chuỗi.

Đề xuất sửa:
- Dùng LocalDate.now() để lấy ngày hiện tại.
- Dùng DateTimeFormatter để parse ngày.
- Vì mã năm chỉ có 2 chữ số, cần chuyển YY thành năm 20YY.
```

// Mã nguồn Java tối ưu cuối cùng sau kiểm chứng

```java
import java.time.LocalDate;
import java.time.DateTimeException;
import java.time.format.DateTimeFormatter;
import java.time.format.ResolverStyle;

public class TicketValidator {

    private static final String TICKET_REGEX = "^BUS-[A-Z]{2}-\\d{6}$";

    public static boolean isValidTicketCode(String ticketCode) {

        if (ticketCode == null || ticketCode.trim().isEmpty()) {
            return false;
        }

        if (!ticketCode.matches(TICKET_REGEX)) {
            return false;
        }

        String datePart = ticketCode.substring(7);

        try {
            LocalDate travelDate = parseYYMMDD(datePart);
            LocalDate today = LocalDate.now();

            return !travelDate.isBefore(today);

        } catch (DateTimeException e) {
            return false;
        }
    }

    private static LocalDate parseYYMMDD(String datePart) {

        String fullDate = "20" + datePart;

        DateTimeFormatter formatter = DateTimeFormatter
                .ofPattern("uuuuMMdd")
                .withResolverStyle(ResolverStyle.STRICT);

        return LocalDate.parse(fullDate, formatter);
    }

    public static void main(String[] args) {

        System.out.println(isValidTicketCode("BUS-HN-260615"));
        System.out.println(isValidTicketCode("BUS-SG-991332"));
        System.out.println(isValidTicketCode("BUS-DN-250101"));
        System.out.println(isValidTicketCode(null));
        System.out.println(isValidTicketCode(""));
        System.out.println(isValidTicketCode("CAR-HN-260615"));
    }
}
```

// Nhận xét cá nhân

Qua bài này, em thấy quy trình dùng AI hiệu quả không nên dừng lại ở bước sinh code. AI có thể tạo ra code đúng cú pháp nhưng vẫn có lỗi logic nghiệp vụ, ví dụ như so sánh `Date` làm mã vé của ngày hôm nay bị hiểu nhầm là quá khứ.

Việc dùng prompt kiểm chứng độc lập giúp phát hiện các lỗi mà prompt đầu tiên có thể bỏ sót. Sau khi kiểm duyệt, code được cải thiện bằng `java.time.LocalDate`, phù hợp hơn với Java hiện đại và đúng yêu cầu nghiệp vụ là chỉ so sánh ngày đi xe, không so sánh giờ phút giây.
