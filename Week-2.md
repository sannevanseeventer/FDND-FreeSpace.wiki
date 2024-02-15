## Flexible block
```html
import type ComponentInterface from "./interface";

import Button from "components/partials/Button";
import Image from "components/partials/Image";

import styles from "./styles.module.scss";

export default function LogoList({
    title,
    link,
    logo_list,
}: ComponentInterface) {
    return (
        <section className={styles["logolist"]}>
             {title} && (
            <h2 className={styles["logolist__title"]}>{title}</h2>
            )
            <ul className={styles["logolist__grid"]}>
                {logo_list.map((logo) => (
                    <li
                        key={logo.label}
                        className={styles["logo-list__logo-block"]}
                    >
                        {logo.url && (
                            <a
                                href={logo.url}
                                className={styles["logo-block__link"]}
                            >
                                <span className="sr-only">{logo.label}</span>
                            </a>
                        )}

                        <Image
                            image={logo.logo}
                            className={styles["logo-block__image"]}
                            customWidth={150}
                        />
                    </li>
                ))}
            </ul>

        {link.url} && (
            <div className={styles["logo-list__button"]}>
                <Button theme="link" url={link.url}>
                    {link.label}
                </Button>
            </div>
)
        </section>
    );
}
    ```