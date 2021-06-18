# Spring Security基于数据库验证登录
## 1.登录实体类User实现UserDetails接口
```
package top.javahai.chatroom.entity;

import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.userdetails.UserDetails;

import java.util.Collection;

/**
 * (User)实体类
 *
 * @author makejava
 * @since 2020-06-16 12:08:01
 */
public class User  implements UserDetails {

    private Integer id;
    /**
    * 登录账号
    */
    private String username;
    /**
    * 昵称
    */
    private String nickname;
    /**
    * 密码
    */
    private String password;
    /**
    * 用户头像
    */
    private String userProfile;
    /**
    * 用户状态id
    */
    private Integer userStateId;
    /**
    * 是否可用
    */
    private Boolean isEnabled;
    /**
    * 是否被锁定
    */
    private Boolean isLocked;


    public Integer getId() {
        return id;
    }

    public void setId(Integer id) {
        this.id = id;
    }

    public String getUsername() {
        return username;
    }

    //账号是否未过期
    @Override
    public boolean isAccountNonExpired() {
        return true;
    }

    //账号是否锁定
    @Override
    public boolean isAccountNonLocked() {
        return  !isLocked;
    }

    @Override
    public boolean isCredentialsNonExpired() {
        return true;
    }

    @Override
    public boolean isEnabled() {
        return  isEnabled;
    }

    public void setUsername(String username) {
        this.username = username;
    }

    public String getNickname() {
        return nickname;
    }

    public void setNickname(String nickname) {
        this.nickname = nickname;
    }

    /**
     * 获取用户拥有的所有角色
     * @return
     */
    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return null;
    }

    public String getPassword() {
        return password;
    }

    public void setPassword(String password) {
        this.password = password;
    }

    public String getUserProfile() {
        return userProfile;
    }

    public void setUserProfile(String userProfile) {
        this.userProfile = userProfile;
    }

    public Integer getUserStateId() {
        return userStateId;
    }

    public void setUserStateId(Integer userStateId) {
        this.userStateId = userStateId;
    }


    public void setEnabled(Boolean enabled) {
        isEnabled = enabled;
    }

    public void setLocked(Boolean locked) {
        isLocked = locked;
    }
}
```
实现接口的方法，这里需要注意isEnabled()和isLocker()方法相当于get方法，需要把之前自动生成 isEnabled和isLocked属性的get方法删除。  
## 2.持久层：UserDao添加loadUserByUsername 方法，对应mapper方法编写sql语句完成功能
```
    /**
     * 根据用户名查询用户对象
     * @param username
     * @return
     */
    User loadUserByUsername(String username);
```
```
<!--根据用户名查询用户 -->
    <select id="loadUserByUsername" resultMap="UserMap">
        select * from chatroom.user where username=#{username}
    </select>
```
## 3.配置类securityConfig ，配置Spring Security的登录流程和密码加密方案
```
/**
 * @author Hai
 * @date 2020/6/16 - 12:31
 */
@Configuration
public class securityConfig extends WebSecurityConfigurerAdapter {
  @Autowired
  UserServiceImpl userService;
  //验证服务
  @Override
  protected void configure(AuthenticationManagerBuilder auth) throws Exception {
     auth.userDetailsService(userService);
  }

  //密码加密
  @Bean
  PasswordEncoder passwordEncoder(){
    return new BCryptPasswordEncoder();
  }

  //登录验证
  @Override
  protected void configure(HttpSecurity http) throws Exception {
     http.authorizeRequests()
             .anyRequest().authenticated()
             .and()
             .formLogin()
          .usernameParameter("username")
          .passwordParameter("password")
          .loginPage("/login")
          .loginProcessingUrl("/doLogin")
          //成功处理
          .successHandler(new AuthenticationSuccessHandler() {
            @Override
            public void onAuthenticationSuccess(HttpServletRequest req, HttpServletResponse resp, Authentication authentication) throws IOException, ServletException {
              resp.setContentType("application/json;charset=utf-8");
              PrintWriter out=resp.getWriter();
              User user=(User) authentication.getPrincipal();
              user.setPassword(null);
              RespBean ok = RespBean.ok("登录成功", user);
              String s = new ObjectMapper().writeValueAsString(ok);
              out.write(s);
              out.flush();
              out.close();
            }
          })
          //失败处理
          .failureHandler(new AuthenticationFailureHandler() {
            @Override
            public void onAuthenticationFailure(HttpServletRequest req, HttpServletResponse resp, AuthenticationException exception) throws IOException, ServletException {
              resp.setContentType("application/json;charset=utf-8");
              PrintWriter out=resp.getWriter();
              RespBean error = RespBean.error("登录失败!");
              if (exception instanceof LockedException){
                error.setMsg("账户已锁定，请联系管理员！");
              }else if (exception instanceof CredentialsExpiredException){
                error.setMsg("密码已过期，请联系管理员！");
              }else if (exception instanceof AccountExpiredException){
                error.setMsg("账户已过期，请联系管理员！");
              }else if (exception instanceof DisabledException){
                error.setMsg("账户被禁用，请联系管理员!");
              }else if (exception instanceof BadCredentialsException){
                error.setMsg("用户名或密码错误，请重新输入！");
              }
              String s = new ObjectMapper().writeValueAsString(error);
              out.write(s);
              out.flush();
              out.close();
            }
          })
          .permitAll()//返回值直接返回
          .and()
          //登出处理
          .logout()
          .logoutUrl("/logout")
          .logoutSuccessHandler(new LogoutSuccessHandler() {
            @Override
            public void onLogoutSuccess(HttpServletRequest req, HttpServletResponse resp, Authentication authentication) throws IOException, ServletException {
              resp.setContentType("application/json;charset=utf-8");
              PrintWriter out=resp.getWriter();
              out.write(new ObjectMapper().writeValueAsString(RespBean.ok("注销成功！")));
              out.flush();
              out.close();
            }
          })
          .permitAll()
          .and()
          .csrf().disable().exceptionHandling();//关闭csrf防御方便调试
  }
}
```
这里使用到的响应实体类RespBean，方便用于前后端的json交互
```
package top.javahai.chatroom.entity;

/**
 * @author Hai
 * @date 2020/4/19 - 23:23
 */
//JSON返回值的实体类
public class RespBean {
  private Integer status;//状态码
  private String msg;//返回消息
  private Object obj;//返回实体

  public static RespBean build(){
    return new RespBean();
  }

  public static RespBean ok(String msg){
    return new RespBean(200,msg,null);
  }
  public static RespBean ok(String msg,Object obj){
    return new RespBean(200,msg,obj);
  }

  public static RespBean error(String msg){
    return new RespBean(500,msg,null);
  }
  public static RespBean error(String msg,Object obj){
    return new RespBean(500,msg,obj);
  }

  private RespBean(){

  }

  private RespBean(Integer status, String msg, Object obj) {
    this.status = status;
    this.msg = msg;
    this.obj = obj;
  }

  public Integer getStatus() {
    return status;
  }

  public RespBean setStatus(Integer status) {
    this.status = status;
    return this;
  }

  public String getMsg() {
    return msg;
  }

  public RespBean setMsg(String msg) {
    this.msg = msg;
    return this;
  }

  public Object getObj() {
    return obj;
  }

  public RespBean setObj(Object obj) {
    this.obj = obj;
    return this;
  }
}
```