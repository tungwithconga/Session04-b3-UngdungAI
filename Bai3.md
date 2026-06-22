# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt

## 1. Phân tích lý do prompt thô dễ bỏ sót lỗi

Prompt chung chung như:

> “Mã này bị lỗi gì?”

rất dễ khiến AI bỏ sót lỗi logic vì câu hỏi không cung cấp đủ định hướng kiểm tra. Đoạn code trong bài **không sai cú pháp**, không gây lỗi compile và cũng không tạo ra exception khi chạy. Vì vậy, nếu chỉ nhìn bề mặt, AI có thể nghĩ chương trình vẫn hợp lệ.

Lỗi thật sự nằm ở **logic vòng lặp bên trong**:

```java
for (int j = i; j < arr.length; j++)
```

Do `j` bắt đầu từ `i`, nên ngay lần kiểm tra đầu tiên, chương trình so sánh:

```java
arr[i] == arr[i]
```

Điều kiện này luôn đúng. Vì vậy, hàm sẽ trả về `arr[0]` ngay ở vòng lặp đầu tiên, kể cả khi mảng không có phần tử trùng lặp.

Ví dụ với mảng:

```java
{1, 2, 3, 4}
```

Mảng này không có phần tử trùng, nhưng code vẫn trả về `1`. Điều này chứng minh lỗi không nằm ở cú pháp mà nằm ở logic xử lý.

Vì vậy, prompt thô dễ bị bỏ sót lỗi vì:

* Không yêu cầu AI kiểm tra logic vòng lặp.
* Không cung cấp test case cụ thể.
* Không nêu rõ kết quả mong đợi và kết quả thực tế.
* Không yêu cầu phân tích độ phức tạp thuật toán.
* Không yêu cầu AI đề xuất cách sửa tối ưu.

---

## 2. Nội dung Prompt tối ưu mới thiết kế

Bạn hãy đóng vai trò là một **Code Auditor chuyên kiểm tra lỗi logic trong Java**.

Tôi có một hàm Java dùng để tìm phần tử trùng lặp đầu tiên trong một mảng số nguyên. Code hiện tại chạy được, không lỗi compile, nhưng có lỗi logic.

Mã nguồn hiện tại:

```java
public class DuplicateFinder {

    // Lỗi logic: j bắt đầu từ i dẫn đến việc phần tử tự so sánh với chính nó
    // arr[i] == arr[i] luôn đúng

    public static Integer findDuplicate(int[] arr) {

        for (int i = 0; i < arr.length; i++) {

            for (int j = i; j < arr.length; j++) {

                if (arr[i] == arr[j]) {

                    return arr[i];

                }

            }

        }

        return null;

    }

}
```

Ca kiểm thử cụ thể:

```java
int[] arr = {1, 2, 3, 4};
```

Kết quả mong đợi:

```java
null
```

Vì mảng không có phần tử trùng lặp.

Kết quả thực tế của code hiện tại:

```java
1
```

Yêu cầu:

1. Phân tích nguyên nhân gốc rễ của lỗi logic.
2. Giải thích vì sao việc để `j = i` khiến phần tử tự so sánh với chính nó.
3. Sửa lại mã nguồn bằng cách sử dụng `HashSet`.
4. Đảm bảo thuật toán có độ phức tạp thời gian là `O(N)` thay vì `O(N²)`.
5. Trả về phần tử trùng lặp đầu tiên nếu có.
6. Nếu không có phần tử trùng lặp, trả về `null`.
7. Trình bày mã nguồn Java hoàn chỉnh trong khối code markdown.
8. Giải thích ngắn gọn bằng tiếng Việt sau đoạn code.

---

## 3. Mã nguồn Java đã sửa hoàn chỉnh sử dụng HashSet

```java
import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {
        Set<Integer> seenNumbers = new HashSet<>();

        for (int number : arr) {
            if (seenNumbers.contains(number)) {
                return number;
            }

            seenNumbers.add(number);
        }

        return null;
    }
}
```

## 4. Giải thích ngắn gọn

Đoạn code đã sửa sử dụng `HashSet` để lưu các phần tử đã xuất hiện trong mảng.

Khi duyệt từng phần tử:

* Nếu phần tử đã có trong `HashSet`, nghĩa là phần tử đó bị trùng, hàm sẽ trả về ngay phần tử đó.
* Nếu phần tử chưa có, chương trình thêm nó vào `HashSet`.
* Nếu duyệt hết mảng mà không phát hiện phần tử trùng, hàm trả về `null`.

Cách làm này tốt hơn vòng lặp lồng nhau vì chỉ cần duyệt mảng một lần. Do đó, độ phức tạp thời gian giảm từ `O(N²)` xuống `O(N)`.
