/**
 * Created by yuyi on 5/6/17.
 */
@Service("emailService")
public class EmailServiceImpl implements SendEmailService {

    private Log log = LogFactory.getLog(EmailServiceImpl.class);
    /**
     * 发送邮件服务
     * @param from 发送人
     * @param to 接受人
     * @param host 指定发送邮件的主机为
     * @param title 标题
     * @param content 发送 HTML 消息, 可以插入html标签
     */
    public void sendEmail(String from, String to, String host, String title, String content) {

        // 获取系统属性
        Properties props = new Properties();
        props.put("mail.smtp.auth", "true");
        props.put("mail.smtp.starttls.enable", "true");
        props.put("mail.smtp.host", "smtp.gmail.com");
        props.put("mail.smtp.port", "587");

        Session session = Session.getDefaultInstance(props,
                new javax.mail.Authenticator() {
                    protected PasswordAuthentication getPasswordAuthentication() {
                        return new PasswordAuthentication(Constant.EMAIL_ORDER_EMAIL_FROM, Constant.EMAIL_PASSWORD);
                    }
                });

        try {

            Message message = new MimeMessage(session);
            message.setFrom(new InternetAddress("TEST"));
            message.setRecipients(Message.RecipientType.TO, InternetAddress.parse(to));
            message.setSubject("Mail subject test");
            message.setContent(content,"text/html; charset=utf-8");

            Transport.send(message);
            System.out.println("mail has been send");

        } catch (MessagingException e) {
            log.error("send mail exception:", e);
        }

    }
}