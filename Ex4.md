# Bài 4: Xây Dựng Yêu Cầu Phi Chức Năng - NFR

## Prompt thiết kế cho Antigravity

``` text
Vai trò (Role):
Bạn là một Senior System Analyst kiêm Solution Architect có kinh nghiệm xây dựng tài liệu SRS/NFR cho hệ thống thương mại điện tử có lưu lượng truy cập lớn.

Mục tiêu (Objective):
Hãy sinh phần Đặc tả Yêu cầu Phi chức năng (Non-Functional Requirements - NFR) cho hệ thống Guai-api của dự án Shop AI, tập trung vào khả năng chịu tải, hiệu năng truy vấn, và bảo mật xác thực JWT.

Ngữ cảnh (Context):
- Hệ thống: Shop AI
- Backend/API: Guai-api
- Cơ sở dữ liệu: MySQL
- Hệ thống có các endpoint tra cứu sản phẩm phục vụ người dùng cuối.
- Hệ thống sử dụng JWT để cấp phát token và xác thực request.
- Hệ thống cần chuẩn bị cho các sự kiện traffic lớn như flash sale, chiến dịch khuyến mãi hoặc ngày cao điểm mua sắm.

Ràng buộc bắt buộc (Constraints):
1. Không viết chung chung. Mỗi NFR phải có chỉ tiêu kỹ thuật có thể đo lường được.
2. Bắt buộc đặc tả NFR cho 3 nhóm sau:
   - Response Time tối đa cho các endpoint tra cứu sản phẩm.
   - Hiệu suất cơ sở dữ liệu MySQL, bao gồm đề xuất chiến lược Indexing.
   - Độ trễ và an toàn bảo mật của luồng cấp phát/xác thực JWT.
3. Với mỗi NFR, hãy trình bày:
   - NFR-ID
   - Nhóm yêu cầu
   - Mô tả yêu cầu
   - Chỉ tiêu kỹ thuật
   - Cách đo lường/kiểm thử
   - Mức ưu tiên
4. Các chỉ tiêu phải phù hợp với hệ thống thương mại điện tử có lượng truy cập cao.
5. Nếu cần giả định, hãy ghi rõ giả định thay vì tự suy diễn nghiệp vụ không có căn cứ.

Định dạng đầu ra (Output Format):
Xuất kết quả dưới dạng Markdown Table gồm các cột:
| NFR-ID | Nhóm | Mô tả yêu cầu | Chỉ tiêu kỹ thuật | Cách đo lường/kiểm thử | Ưu tiên |
```

------------------------------------------------------------------------

## Bảng tài liệu NFR do AI sinh ra

  ---------------------------------------------------------------------------------------------------
  NFR-ID      Nhóm            Mô tả yêu   Chỉ tiêu kỹ thuật                 Cách đo       Ưu tiên
                              cầu                                           lường/kiểm    
                                                                            thử           
  ----------- --------------- ----------- --------------------------------- ------------- -----------
  NFR-01      Response Time   Các         Thời gian phản hồi trung bình ≤   Dùng          Cao
                              endpoint    500ms với 95% request thành công. JMeter/k6     
                              tra cứu                                       kiểm thử tải  
                              danh sách                                     với số lượng  
                              sản phẩm                                      người dùng    
                              phải phản                                     đồng thời giả 
                              hồi nhanh                                     lập.          
                              trong điều                                                  
                              kiện tải                                                    
                              thông                                                       
                              thường.                                                     

  NFR-02      Response Time   Endpoint    P95 response time ≤ 800ms trong   Đo P95        Cao
                              xem chi     điều kiện tải cao.                latency bằng  
                              tiết sản                                      APM hoặc load 
                              phẩm phải                                     test.         
                              đảm bảo                                                     
                              phản hồi ổn                                                 
                              định khi                                                    
                              nhiều người                                                 
                              dùng truy                                                   
                              cập cùng                                                    
                              lúc.                                                        

  NFR-03      Response Time   Hệ thống    P99 response time không vượt quá  Thực hiện     Cao
                              phải duy    1500ms trong thời gian cao điểm.  stress test   
                              trì khả                                       với kịch bản  
                              năng phản                                     tăng tải theo 
                              hồi khi                                       từng mức.     
                              diễn ra                                                     
                              flash sale                                                  
                              hoặc                                                        
                              traffic                                                     
                              tăng đột                                                    
                              biến.                                                       

  NFR-04      MySQL           Các truy    Tạo index cho các trường thường   Dùng          Cao
              Performance     vấn tra cứu dùng để lọc/tìm kiếm như          `EXPLAIN` để  
                              sản phẩm    `product_name`, `category_id`,    kiểm tra truy 
                              phải được   `brand_id`, `price`, `status`.    vấn có sử     
                              tối ưu bằng                                   dụng index.   
                              Index phù                                                   
                              hợp.                                                        

  NFR-05      MySQL           Truy vấn    Các truy vấn phân trang phải      Kiểm tra      Cao
              Performance     danh sách   tránh full table scan trên bảng   execution     
                              sản phẩm có sản phẩm lớn.                     plan và thời  
                              phân trang                                    gian query    
                              không được                                    khi bảng có   
                              quét toàn                                     dữ liệu lớn.  
                              bộ bảng khi                                                 
                              dữ liệu                                                     
                              lớn.                                                        

  NFR-06      MySQL           Cơ sở dữ    Sử dụng composite index phù hợp,  So sánh thời  Cao
              Performance     liệu phải   ví dụ                             gian truy vấn 
                              hỗ trợ hiệu `(category_id, status, price)`.   trước và sau  
                              quả các                                       khi thêm      
                              truy vấn                                      index.        
                              lọc theo                                                    
                              danh mục,                                                   
                              trạng thái                                                  
                              và khoảng                                                   
                              giá.                                                        

  NFR-07      MySQL           Hệ thống    95% truy vấn sản phẩm hoàn thành  Theo dõi slow Trung bình
              Performance     phải kiểm   trong ≤ 300ms ở tầng database.    query log và  
                              soát thời                                     metrics từ    
                              gian thực                                     database      
                              thi truy                                      monitoring.   
                              vấn sản                                                     
                              phẩm.                                                       

  NFR-08      JWT Security    Quá trình   Thời gian sinh JWT ≤ 100ms sau    Đo latency    Cao
                              cấp phát    khi xác thực thông tin đăng nhập  của API login 
                              JWT sau     hợp lệ.                           trong         
                              đăng nhập                                     integration   
                              phải có độ                                    test và load  
                              trễ thấp.                                     test.         

  NFR-09      JWT Security    Quá trình   JWT verification overhead ≤       Đo thời gian  Cao
                              xác thực    50ms/request.                     xử lý tại JWT 
                              JWT trên                                      Security      
                              mỗi request                                   Filter.       
                              không được                                                  
                              làm tăng                                                    
                              đáng kể độ                                                  
                              trễ hệ                                                      
                              thống.                                                      

  NFR-10      JWT Security    JWT phải    100% request tới endpoint được    Kiểm thử      Cao
                              được kiểm   bảo vệ phải đi qua JWT            security bằng 
                              tra tính    validation.                       các token hết 
                              hợp lệ, chữ                                   hạn, sai chữ  
                              ký và thời                                    ký, token     
                              hạn trước                                     rỗng hoặc     
                              khi cho                                       token bị sửa  
                              phép truy                                     đổi.          
                              cập API.                                                    

  NFR-11      JWT Security    Token hết   Access Token hết hạn phải bị từ   Viết test     Cao
                              hạn không   chối và trả về HTTP 401           case với      
                              được tiếp   Unauthorized.                     expired       
                              tục sử dụng                                   token.        
                              để truy cập                                                 
                              tài nguyên.                                                 

  NFR-12      JWT Security    Hệ thống    JWT chỉ được truyền qua HTTPS;    Review cấu    Cao
                              phải hạn    không ghi token đầy đủ vào log.   hình bảo mật  
                              chế rủi ro                                    và kiểm tra   
                              lộ token                                      log hệ thống. 
                              trong quá                                                   
                              trình                                                       
                              truyền dữ                                                   
                              liệu.                                                       

  NFR-13      JWT Security    Cơ chế phân Người dùng chỉ được truy cập API  Kiểm thử truy Cao
                              quyền RBAC  phù hợp với role được gán trong   cập chéo role 
                              phải được   token.                            như Customer  
                              áp dụng sau                                   gọi API       
                              khi JWT hợp                                   Admin.        
                              lệ.                                                         

  NFR-14      Observability   Hệ thống    Ghi nhận metrics về response      Dùng APM/log  Trung bình
                              phải có khả time, database query time, JWT    monitoring để 
                              năng theo   validation failure.               kiểm tra      
                              dõi hiệu                                      dashboard và  
                              năng và lỗi                                   cảnh báo.     
                              liên quan                                                   
                              đến NFR.                                                    
  ---------------------------------------------------------------------------------------------------
