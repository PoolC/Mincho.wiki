인수테스트 도중에 제목에 관련된 문제가 발생했다.
``` /post/dto/PostResponse.java
@Getter
public class PostResponse {
    private final Long postId;
    private final String memberUuid;
    private final String memberName;
    private final String title;
    private final String body;
    private final LocalDateTime createdAt;
    private final List<Comment> comments;
    private final Long commentCount;

    public PostResponse(Post post) {
        this.postId = post.getId();
        this.memberUuid = post.getMember().getUUID();
        this.memberName = post.getMember().getName();
        this.title = post.getTitle();
        this.body = post.getBody();
        this.createdAt = post.getCreatedAt();
        this.comments = post.getCommentList();
        this.commentCount = (long) this.comments.size();
    }
}

```
이었는데 생성자를 다음과 같이 넣어줬을 때 에러가 해결했다. 이때 @JsonCreator를 넣지 않아도 문제를 해결되었다. Jackson에 관련된 에러인데,  @JsonCreator의 역할은 뭘까?
```
@Getter
public class PostResponse {
    private final Long postId;
    private final String memberUuid;
    private final String memberName;
    private final String title;
    private final String body;
    private final LocalDateTime createdAt;
    private final List<Comment> comments;
    private final Long commentCount;

    @JsonCreator
    public PostResponse(Long postId, String memberUuid, String memberName, String title, String body, LocalDateTime createdAt, List<Comment> comments, Long commentCount) {
        this.postId = postId;
        this.memberUuid = memberUuid;
        this.memberName = memberName;
        this.title = title;
        this.body = body;
        this.createdAt = createdAt;
        this.comments = comments;
        this.commentCount = commentCount;
    }


    public PostResponse(Post post) {
        this.postId = post.getId();
        this.memberUuid = post.getMember().getUUID();
        this.memberName = post.getMember().getName();
        this.title = post.getTitle();
        this.body = post.getBody();
        this.createdAt = post.getCreatedAt();
        this.comments = post.getCommentList();
        this.commentCount = (long) this.comments.size();
    }
}
```