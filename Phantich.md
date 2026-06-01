1. Vai trò của UserDetailsService

UserDetailsService là thành phần giúp Spring Security tìm thông tin người dùng khi đăng nhập.

Khi người dùng nhập:

username
password

Spring Security sẽ gọi:

loadUserByUsername(username)

Nhiệm vụ của CustomUserDetailsService là:

Nhận username
→ Tìm user trong database
→ Lấy password đã hash
→ Lấy danh sách roles
→ Trả về UserDetails cho Spring Security

Ví dụ:

@Service
public class CustomUserDetailsService implements UserDetailsService {

    private final UserRepository userRepository;

    public CustomUserDetailsService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    @Override
    public UserDetails loadUserByUsername(String username) 
            throws UsernameNotFoundException {

        UserEntity user = userRepository.findByUsername(username)
                .orElseThrow(() -> 
                        new UsernameNotFoundException("User not found: " + username)
                );

        return User.builder()
                .username(user.getUsername())
                .password(user.getPassword())
                .roles(user.getRoles().toArray(new String[0]))
                .build();
    }
}
2. Vai trò của PasswordEncoder

PasswordEncoder dùng để so sánh mật khẩu người dùng nhập vào với mật khẩu đã được mã hóa trong database.

Ví dụ database lưu:

$2a$10$eImiTXuWVxfM37uY4JANj...

Người dùng nhập:

123456

Spring Security sẽ không so sánh trực tiếp:

123456 == hash trong DB

Mà dùng:

passwordEncoder.matches(rawPassword, encodedPassword)
Vì sao không được lưu plain text password?

Lưu mật khẩu dạng văn bản thuần túy là cực kỳ nguy hiểm.

Ví dụ database lưu:

username: an
password: 123456

Nếu hacker lấy được database, toàn bộ tài khoản sẽ bị lộ ngay lập tức.

Ngay cả khi database có firewall, phân quyền, backup,... vẫn không an toàn tuyệt đối vì có thể bị lộ qua:

SQL Injection
Lộ file backup
Nhân viên nội bộ truy cập sai mục đích
Server bị chiếm quyền
Log vô tình ghi ra password

Vì vậy mật khẩu phải được mã hóa một chiều bằng thuật toán an toàn.

Vì sao NoOpPasswordEncoder nguy hiểm?

NoOpPasswordEncoder nghĩa là không mã hóa mật khẩu.

Ví dụ:

.password("{noop}123456")

hoặc dùng:

NoOpPasswordEncoder.getInstance()

Điều này chỉ phù hợp để demo cực kỳ đơn giản, không được dùng trong hệ thống thật.

Vấn đề:

Mật khẩu lưu y nguyên
Ai đọc database cũng thấy mật khẩu
Không chống được lộ dữ liệu
Không bảo vệ được người dùng
Vì sao nên dùng BCryptPasswordEncoder?

BCryptPasswordEncoder được khuyến nghị vì:

Mã hóa một chiều, không thể giải mã ngược
Tự sinh salt để chống rainbow table
Có cost factor để làm chậm brute-force
Cùng một mật khẩu nhưng mỗi lần hash ra kết quả khác nhau
Phù hợp cho ứng dụng web hiện đại

Ví dụ cùng password 123456, BCrypt có thể tạo ra nhiều hash khác nhau:

$2a$10$abc...
$2a$10$xyz...

Nhưng khi kiểm tra bằng matches(), hệ thống vẫn biết mật khẩu nhập vào có đúng hay không.