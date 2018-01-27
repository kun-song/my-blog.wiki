```scala
public class Chapter1 {
    private static final int ONE_WEEK_SECODS = 7 * 86400;
    private static final int VOTE_SCORE = 432;
    private static final int ARTICLES_PER_PAGE = 25;

    public void run() {
        Jedis conn = new Jedis(Constants.ip, Constants.port);

        conn.select(15);

        // 发布文章
        String articleId = postArticle(conn, "songkun", "A title", "http://www.baidu.com");

        System.out.println("Post a new article with id = " + articleId);
        System.out.println("It's HASH looks like:");

        Map<String, String> articleData = conn.hgetAll("article:" + articleId);
        for (Map.Entry<String, String> entry : articleData.entrySet()) {
            System.out.println(" " + entry.getKey() + ": " + entry.getValue());
        }

        System.out.println();

        // 投票
        articleVote(conn, "name1", "article:" + articleId);
        articleVote(conn, "name2", "article:" + articleId);
        List<Map<String, String>> articles = getArticles(conn, 1);
        printArticles(articles);
        assert articles.size() >= 1;



    }

    private void articleVote(Jedis conn, String user, String article) {
        long cutoff = (System.currentTimeMillis() / 1000) - ONE_WEEK_SECODS;
        if (conn.zscore("time:", article) < cutoff) return;

        String articleId = article.substring(article.indexOf(":") + 1);

        if (conn.sadd("voted:" + articleId, user) == 1) {
            conn.zincrby("score:", VOTE_SCORE, article);
            conn.hincrBy(article, "votes", 1L);
        }
    }

    private List<Map<String, String>> getArticles(Jedis conn, int page) {
        return getArticles(conn, page, "score:");
    }

    private List<Map<String, String>> getArticles(Jedis conn, int page, String order) {
        int start = (page - 1) * ARTICLES_PER_PAGE;
        int end = start + ARTICLES_PER_PAGE - 1;

        Set<String> ids = conn.zrange(order, start, end);
        List<Map<String, String>> articles = new ArrayList<Map<String, String>>();
        for (String id : ids) {
            Map<String, String> articleData = conn.hgetAll(id);
            articleData.put("id", id);
            articles.add(articleData);
        }

        return articles;
    }

    // 发布文章
    private String postArticle(Jedis conn, String user, String title, String link) {
        // 1. 通过 article: 计数器获取文章 ID
        String articleId = String.valueOf(conn.incr("article:"));

        // 2. 为新增文章创建 voted:xxxx set，保存为其投过票的用户
        String voted = "voted:" + articleId;
        conn.sadd(voted, user);
        conn.expire(voted, ONE_WEEK_SECODS);

        // 3. 为新增文章创建 article:xxxx hash map set，保存文章属性
        long now = System.currentTimeMillis() / 1000;
        String article = "article:" + articleId;
        HashMap<String, String> articleData = new HashMap<String, String>();

        articleData.put("title", title);
        articleData.put("link", link);
        articleData.put("user", user);
        articleData.put("now", String.valueOf(now));
        articleData.put("votes", "1");

        conn.hmset(article, articleData);  // hash map set

        // 4. 将新增文章添加到 zset
        conn.zadd("score:", now + VOTE_SCORE, article);  // zset
        conn.zadd("time:", now, article);  // zset

        return articleId;
    }

    private void printArticles(List<Map<String,String>> articles){
        for (Map<String,String> article : articles){
            System.out.println("  id: " + article.get("id"));
            for (Map.Entry<String,String> entry : article.entrySet()){
                if (entry.getKey().equals("id")){
                    continue;
                }
                System.out.println("    " + entry.getKey() + ": " + entry.getValue());
            }
        }
    }

    public static void main(String[] args) {
        new Chapter1().run();
    }

}
```