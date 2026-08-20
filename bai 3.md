## **Phân tích lỗi sai & hiện tượng**

Lỗi cốt lõi nằm ở việc cấu hình **`chunkSize = 100` và `overlap = 0`**.

TokenTextSplitter splitter \= new TokenTextSplitter(100, 0, 1, 1000, true);

Ở đây, `100` là kích thước chunk rất nhỏ đối với một tài liệu hướng dẫn nghiệp vụ dài khoảng 10.000 từ, trong khi `overlap = 0` nghĩa là **hai chunk liên tiếp hoàn toàn không có phần nội dung trùng nhau**.

Ví dụ, một quy trình có thể được viết:

> "Nếu sản phẩm bị sọc màn hình trong vòng 7 ngày kể từ ngày mua và lỗi được xác định là lỗi kỹ thuật từ nhà sản xuất thì khách hàng được đổi sản phẩm mới..."

Nếu câu này bị cắt thành:

**Chunk 1:**

> "Nếu sản phẩm bị sọc màn hình trong vòng 7 ngày kể từ ngày mua và lỗi được xác định..."

**Chunk 2:**

> "...là lỗi kỹ thuật từ nhà sản xuất thì khách hàng được đổi sản phẩm mới..."

Khi embedding từng chunk riêng biệt, thông tin về **điều kiện** nằm ở chunk 1 nhưng **kết quả xử lý** lại nằm ở chunk 2\.

Khi người dùng hỏi:

> "Thiết bị bị sọc màn hình sau 7 ngày mua thì được đổi mới hay sửa chữa?"

Vector search có thể chỉ lấy được một chunk chứa điều kiện nhưng không chứa kết luận, hoặc ngược lại. LLM vì thế không có đủ ngữ cảnh để hiểu toàn bộ quy trình và có thể trả lời rằng tài liệu không đề cập hoặc đưa ra kết luận sai.

Đây chính là hiện tượng **semantic loss tại ranh giới chunk**.

---

## **Giải pháp cấu hình Chunking tối ưu**

Đối với tài liệu CRM Guideline chứa nhiều quy trình, điều kiện và kết quả xử lý, nên tăng kích thước chunk và sử dụng **overlap** để giữ lại ngữ cảnh giữa các chunk.

Một cấu hình hợp lý:

* **`chunkSize = 800` tokens**  
* **`overlap = 100` tokens**

Tức là mỗi chunk khoảng 800 token và hai chunk liên tiếp có khoảng 100 token trùng nhau.

Ví dụ:

Chunk 1: \[----------- 800 tokens \-----------\]

                                      \[100\]

Chunk 2:                         \[100\]\[----------- 800 tokens \-----------\]

Nhờ phần overlap, nếu một câu hoặc một quy tắc nằm gần ranh giới chunk thì thông tin quan trọng vẫn có khả năng xuất hiện ở cả hai chunk.

### **Vì sao chọn 800 / 100?**

**Chunk 800 tokens** đủ lớn để chứa một đoạn hướng dẫn gồm:

* Điều kiện áp dụng  
* Đối tượng áp dụng  
* Thời gian  
* Cách xử lý  
* Ngoại lệ

Điều này phù hợp với câu hỏi nghiệp vụ có nhiều điều kiện như "nếu... thì...".

**Overlap 100 tokens** tương đương khoảng 12,5% kích thước chunk. Đây là mức cân bằng giữa việc giữ ngữ cảnh và tránh tạo quá nhiều dữ liệu trùng lặp trong Vector Store.

Không nên đặt overlap quá lớn vì sẽ làm tăng số lượng chunk, tăng chi phí embedding và tạo nhiều dữ liệu trùng lặp.

Ngoài ra, với tài liệu Markdown, lý tưởng nhất là **ưu tiên chia theo cấu trúc Markdown/section trước**, sau đó mới dùng `TokenTextSplitter` để chia những section quá dài. Cách này giúp hạn chế việc cắt ngang tiêu đề, quy trình hoặc các mục liên quan.

---

## **Mã nguồn Java đề xuất sau khi refactor**

@Service

public class DocumentIngestionService {

    @Autowired

    private VectorStore vectorStore;

    public void ingest(Resource resource) {

        // Đọc tài liệu Markdown

        MarkdownDocumentReader reader \=

                new MarkdownDocumentReader(resource);

        List\<Document\> rawDocs \= reader.read();

        // Chia tài liệu thành các chunk có kích thước phù hợp

        // chunkSize: 800 tokens

        // overlap: 100 tokens

        TokenTextSplitter splitter \=

                new TokenTextSplitter(

                        800,

                        100,

                        1,

                        1000,

                        true

                );

        List\<Document\> splitDocs \= splitter.apply(rawDocs);

        // Lưu các chunk vào Vector Store

        vectorStore.accept(splitDocs);

    }

}

### **Kết luận**

Cấu hình cũ:

TokenTextSplitter(100, 0, 1, 1000, true)

có hai vấn đề chính:

**`chunkSize = 100` quá nhỏ** → một quy trình nghiệp vụ dễ bị chia thành nhiều mảnh không đầy đủ.

**`overlap = 0`** → không có phần nội dung nối giữa hai chunk → dễ mất quan hệ giữa **điều kiện → xử lý → kết quả**.

Cấu hình đề xuất:

TokenTextSplitter(800, 100, 1, 1000, true)

giúp mỗi chunk chứa được nhiều ngữ cảnh hơn và `overlap = 100` giúp bảo toàn thông tin ở vùng ranh giới. Đối với CRM Guideline, đây là cách tiếp cận an toàn hơn cho hệ thống RAG vì mục tiêu không chỉ là tìm đúng từ khóa mà phải **lấy được đầy đủ ngữ nghĩa của một quy trình nghiệp vụ**.

