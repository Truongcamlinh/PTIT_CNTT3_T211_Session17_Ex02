Lỗi nằm ở dòng này:

tokenProvider.validateToken(jwt, null)

Trong JwtTokenProvider mẫu, validateToken thường cần:

validateToken(String token, UserDetails userDetails)

để kiểm tra:

username.equals(userDetails.getUsername())

Nhưng lại truyền null, nên khi validate:

userDetails.getUsername()

sẽ bị lỗi NullPointerException, hoặc trả về false.

Vì vậy đoạn này không chạy tiếp:

UserDetails userDetails = userDetailsService.loadUserByUsername(username);

và cũng không có dòng nào set authentication vào:

SecurityContextHolder.getContext().setAuthentication(authentication);

Kết quả là Spring Security không biết user đã đăng nhập, nên trả về 403 Forbidden.